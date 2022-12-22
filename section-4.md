
# 概要

本章主要也是一个实验, 使用terraform在AWS上deploy一个web server  

aws console使用的相关的就略过了, 不再详细的记录

实验的内容大概包括

- 创建一个vpc  
    - 在vpc内创建一个subnet  
    ※ 还要将这个sebnet配成公有子网, 具体来说就是下边两个
    - 为vpc添加一个internet GateWay
    - 设定subnet的route table  
- 做一个用来 login 我们 ec2 的key pair
- 创建一个ec2实例, 包括
    - vpc/subnet的选定
    - ssh的secret-key的设定
    - ami镜像的设定
    - storage的选定
    - sg的设定
- 再已创建的ec2上安装nginx服务  
直接使用apt安装就行, 具体的命令可以参考下边:   
    - 先更新以下apt的源  
        ```sudo apt-get update```
    - 安装nginx   
        ```sudo apt-get install nginx```
    - 安装完成时应该会自动启动服务, 查看一下nginx的状态  
        ```sudo service nginx status```
    - 最后, 使用curl命令get一下本地80端口   
        ```curl localhost```


# 关于 AWS cli 

在之前我们之前的例子中, provider的credentials我们会通过下边的方法进行设定

```
....

provider "aws" {
  access_key = var.aws_access_key
  secret_key = var.aws_secret_key
  region     = var.aws_regions[0]
}

....
```

但实际上, 如果在我们的系统上安装了aws cli,   
那么terraform在执行是会自动的读取使用aws cli的相关设定 ,   
这里tf文件内的整个 provider 部分都都可以省略

## aws-cli 的 install

直接参见aws的官方doc , 就不过多赘述了 , 不难  
<https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>

安装完成后 , 顺手 ``` aws --version``` 简单确认一下

```
$ aws --version
aws-cli/1.14.44 Python/3.6.8 Linux/5.10.102.1-microsoft-standard-WSL2 botocore/1.8.48
```

## aws-cli 的设定

运行命令 ``` aws configure ``` , 执行结果如下  
依次输入自己的Access-key-ID和Secret-Access-Key即可  
同时还可以选定默认region

```
$ aws configure
AWS Access Key ID [None]: ****************
AWS Secret Access Key [None]: ************6**********lz91IDAm+2k
Default region name [None]: ap-northeast-1
Default output format [None]: json
```

执行命令 ```aws configure list``` 查看当前的aws-cli设置内容
```
$ aws configure list
      Name                    Value             Type    Location
      ----                    -----             ----    --------
   profile                <not set>             None    None
access_key     ****************B4XB shared-credentials-file
secret_key     ****************m+2k shared-credentials-file
    region           ap-northeast-1       config-file   ~/.aws/config
```

> aws-cli的相关设定都是放在用户的 home 下  
> .aws文件夹内config和credentials文件中  
> 也可以通过下边的方式查看  
> ```
> $ ls ~/.aws/
> config  credentials
> $ cat ~/.aws/config
> [default]
> region = eu-central-1
> output = json
> $ cat ~/.aws/credentials
> [default]
> aws_access_key_id = ****************
> aws_secret_access_key = ************6**********lz91IDAm+2k
> $
> ```


## 结果测试

aws-cli的配置完成后 , tf文件中provider "aws"块就可以删掉了.   
不声明的话region也会使用aws-cli设定的默认region

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

resource "aws_vpc" "vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags = {
    Name = "my-vpc"
  }
}
```

# 使用terrform定义ec2用的key pair


aws_key_pair 示例: 

```
resource "aws_key_pair" "deployer" {
  key_name   = "deployer-key"
  public_key = "ssh-rsa XXXXXXXXXXXXXXXX email@example.com"
}
```

> 官方的文档:   
<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair>


除了上边这种方法以外  
还可以使用 terraform 提供的 tls_provite_key 来定义key pair

tls_private_key 是一种 resource , (只在本地生成使用? )
>参考文档  
<https://registry.terraform.io/providers/hashicorp/tls/latest/docs/resources/private_key>

tls_private_key 示例:

```
# ECDSA key with P384 elliptic curve
resource "tls_private_key" "ecdsa-p384-example" {
  algorithm   = "ECDSA"
  ecdsa_curve = "P384"
}

# RSA key of size 4096 bits
resource "tls_private_key" "rsa-4096-example" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

# ED25519 key
resource "tls_private_key" "ed25519-example" {
  algorithm = "ED25519"
}
```





结合前边的, 我们可以对ec2使用的key pair进行如下的定义

[ssh.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section4-Deploy-a-Web-Server/ssh.tf)

```
resource "tls_private_key" "ssh-key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "deployer" {
  key_name   = "deployer-key"
  public_key = tls_private_key.ssh-key.public_key_openssh
}
```
> ※ 注意: tls_private_key在apply后可以提供多个内容  
> 可能用到的比如
> - public_key_openssh  
> private_key_openssh
>
> - public_key_pem  
> private_key_pem  
> private_key_pem_pkcs8
>
> - public_key_fingerprint_md5  
> public_key_fingerprint_sha256
> 
> aws_key_pair中public_key使用的是 public_key_openssh



terraform apply  执行结果: 

```
$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are
indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_key_pair.deployer will be created
  + resource "aws_key_pair" "deployer" {
      + arn             = (known after apply)
      + fingerprint     = (known after apply)
      + id              = (known after apply)
      + key_name        = "deployer-key"
      + key_name_prefix = (known after apply)
      + key_pair_id     = (known after apply)
      + key_type        = (known after apply)
      + public_key      = (known after apply)
      + tags_all        = (known after apply)
    }

  # tls_private_key.ssh-key will be created
  + resource "tls_private_key" "ssh-key" {
      + algorithm                     = "RSA"
      + ecdsa_curve                   = "P224"
      + id                            = (known after apply)
      + private_key_openssh           = (sensitive value)
      + private_key_pem               = (sensitive value)
      + private_key_pem_pkcs8         = (sensitive value)
      + public_key_fingerprint_md5    = (known after apply)
      + public_key_fingerprint_sha256 = (known after apply)
      + public_key_openssh            = (known after apply)
      + public_key_pem                = (known after apply)
      + rsa_bits                      = 4096
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

tls_private_key.ssh-key: Creating...
tls_private_key.ssh-key: Creation complete after 1s [id=5885d5e2a5035656001bb9de04b17e6f76164b58]
aws_key_pair.deployer: Creating...
aws_key_pair.deployer: Creation complete after 1s [id=deployer-key]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

```

在aws是console中也可以看到,  
名为deployer-key的key pair被做成了
![](https://github.com/heda491001/udemy-terraform-course-note.wiki/blob/master/image/section-4/aws-deployer-key-pair.png)


