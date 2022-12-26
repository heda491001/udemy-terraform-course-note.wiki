
# 概要

本章主要也是一个实验, 使用terraform在AWS上deploy一个web server  

aws console使用的相关的就略过了, 不再详细的记录

实验的内容大概包括

- 做一个用来 login 我们 ec2 的key pair
- 创建一个vpc  
    - 在vpc内创建一个subnet  
    ※ 还要将这个sebnet配成公有子网, 具体来说就是下边两个
    - 为vpc添加一个internet GateWay
    - 设定subnet的route table  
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
![](image/section-4-aws-deployer-key-pair.png)


# 创建 VPC 和网络相关的设定

network相关的内容都在文件 [network.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section4-Deploy-a-Web-Server/network.tf) 中  , 就不整个贴在这里了  
但接下来以resource单位简单的一一说明一下  
包括:
1. <a href="#p1"> VPC 的定义  </a>
2. <a href="#p2"> vpc子网的设定  </a>
3. <a href="#p3"> Internet 网关(internet gateway)   </a>
4. <a href="#p4"> 路由表(route table)的设定   </a>
5. <a href="#p5"> Route association 设定  </a>
6. <a href="#p6"> Security Group    </a>


## <a id="p1">1. VPC 的定义  </a>
这部分没什么可说的, 之前的例子中已经多次的做过了

```
# create vpc
resource "aws_vpc" "my_vpc" {
    cidr_block           = "10.0.0.0/16"
    instance_tenancy     = "default"
    enable_dns_hostnames = true
    tags = {
        Name = "My VPC"
    }
}
```    
定义的内容:   
- 创建了一个名字叫 my_vpc 的 vpc resource  
    　※ 注意这里的名字是terraform内使用的resource名  
    　　 下边的tag中name的定义才是aws中name tag
- cidr_block  
　　vpc 的IP范围(cidr_block)是 "10.0.0.0/16"
- instance_tenancy  
　　关于这个参数直接贴一下官方文档了, 说真的有点没太看懂  
　　感觉意思是: 规定了vpc中的instance是否必须为dedicate实例  
　　默认为 : false
<https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc#instance_tenancy>
- enable_dns_hostnames  
　对应了 aws-vpc 的 enableDnsHostnames 属性  
　指: 是否为分配了公有ip的实例分配一个DNS hostname
　默认为 : false
- tags  
　设定vpc的tag  
　几乎所有的aws resource都有可以有这个选项, 以后对于其他的resource就不重复说明了


## <a id="p2">2. vpc子网的设定  </a>
    子网(subnet)的定义如下  
    ```
    # Create a Subnet 
    resource "aws_subnet" "my_subnet" {
      vpc_id     = aws_vpc.my_vpc.id
      cidr_block = "10.0.1.0/24"
      tags = {
        Name = "My Subnet"
      }
    }
    ```
    本例中subnet只做了最基本被要求的定义  
    参数和前边的vpc也基本重复就不过多赘述了


## <a id="p3">3. Internet 网关(internet gateway)  </a> 
    示例: 
    ```
    # internet gateway
    resource "aws_internet_gateway" "my_internet_gateway" {
      vpc_id = aws_vpc.my_vpc.id

      tags = {
        Name = "My Internet Gateway"
      }
    }
    ```
    Internet网关一共就这两个可以设定的参数  
    　　vpc_id : 给Internet网关指定一个使用的vpc  
    　　tags : 跟其他的resource一样  

##  <a id="p4">4. 路由表(route table)的设定 </a>
    ```
    # route table
    resource "aws_route_table" "my_route_table" {
      vpc_id = aws_vpc.my_vpc.id

      route {
        cidr_block = "0.0.0.0/0"
        gateway_id = aws_internet_gateway.my_internet_gateway.id
      }

      tags = {
        Name = "Route Table"
      }
    }
    ```
    主要的参数:   
    　　vpc_id (必须)  
    　　　　路由表所在的vpc  
    　　　　※ 注意和下的route association区分  
    　　route (可选)  
    　　　　路由条目的list   
    　　　　以一个block来定义

> ※ terraform也支持通过aws_route来定义单条路由  
文档: <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route>

## <a id="p5">5.  Route association 设定</a>
    将 route_table 和指定的 vpc/subnet 进行关联  

    ```
    # Create a Route association
    resource "aws_route_table_association" "my_rt_association" {
      subnet_id      = aws_subnet.my_subnet.id
      route_table_id = aws_route_table.my_route_table.id
    }
    ```

> ※  
不是太理解这么做的用意, 不过确实是对应了aws的vpc和subnet设定中的route-table-association.

## <a id="p6">6.  Security Group </a>
    定义给ec2实例使用的SG
    ```
    # create security group
    resource "aws_security_group" "my_sg" {
      name   = "HTTP and SSH"
      vpc_id = aws_vpc.my_vpc.id
    
      ingress {
        from_port   = 80
        to_port     = 80
        protocol    = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
      }
    
      ingress {
        from_port   = 22
        to_port     = 22
        protocol    = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
      }
    
      egress {
        from_port   = 0
        to_port     = 0
        protocol    = -1
        cidr_blocks = ["0.0.0.0/0"]
      }
    }
    ```
    注意一下这里的ingress和egress定义的写法  
    　　可以重复写, 相当于保存在一个列表里  
    　　具体的可以参考这篇文档
    <https://developer.hashicorp.com/terraform/language/attr-as-blocks?_ga=2.5792368.2108334380.1671665830-1056670876.1669357286>


执行terraform apply


```

.....

  Enter a value: yes

aws_vpc.my_vpc: Creating...
aws_vpc.my_vpc: Still creating... [10s elapsed]
aws_vpc.my_vpc: Creation complete after 12s [id=vpc-XXXXXXX]
aws_internet_gateway.my_internet_gateway: Creating...
aws_subnet.my_subnet: Creating...
aws_security_group.my_sg: Creating...
aws_internet_gateway.my_internet_gateway: Creation complete after 1s [id=igw-XXXXXXXX]
aws_route_table.my_route_table: Creating...
aws_subnet.my_subnet: Creation complete after 1s [id=subnet-XXXXXXX]
aws_route_table.my_route_table: Creation complete after 2s [id=rtb-XXXXXX]
aws_route_table_association.my_rt_association: Creating...
aws_route_table_association.my_rt_association: Creation complete after 0s [id=rtbassoc-XXXXX]
aws_security_group.my_sg: Creation complete after 4s [id=sg-XXXXX]

Apply complete! Resources: 6 added, 0 changed, 0 destroyed.

```