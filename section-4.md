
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


# 创建ec2实例

ec2 的设定文件如下  
[ec2.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section4-Deploy-a-WebServer/ec2.tf)


```
# Create a EC2 Instance (Ubuntu 2204)
resource "aws_instance" "node" {
  instance_type          = var.instance_type
  ami                    = var.ami_ubuntu
  key_name               = aws_key_pair.deployer.id
  vpc_security_group_ids = [aws_security_group.my_sg.id]
  subnet_id              = aws_subnet.my_subnet.id

  tags = {
    Name = "TF Generated EC2"
  }


  root_block_device {
    volume_size = 10
  }

  user_data = <<-EOL
  #!/bin/bash -xe
  sudo apt update
  sudo apt install nginx --yes 
  EOL
}
```
第一大块, 就是上边的ec2实例的相关设定
具体设定也没有什么好多说的, 都是 aws 的内容
- instance_type  
    实例的类型 
- ami            
  使用的ami镜像的 id 
- key_name  
用来login ec2的 key-pair 的 id  
可以看到这里使用了之前定义 deployer
- vpc_security_group_ids  
ec2的 sg 设定, 使用了前面定义的 my_sg
- subnet_id  
使用的subnet, 使用了前面定义的 my_subnet
- tag  
给ec2添加的tag
- user data  
ec2 的 user data , 不多赘述了 , ec2在init阶段只执行一次的命令

> note1:  
这里的 instance_type 和 ami 两个参数使用了变量,  
变量的具体定义在文件 [variable.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section4-Deploy-a-WebServer/variable.tf) 中

> note2:    ※ 自己做的时候踩了个坑, 姑且记录一下  
>结论: 使用的 ami 的 id 最好先确认一下  
>- 我一开始是直接抄了老师代码里的设定  
>执行后启动ec2实例的时候报错说找不到resource  
>  ```
>  │ Error: error collecting instance settings: couldn't find >resource
>  │
>  │   with aws_instance.node,
>  │   on ec2.tf line 2, in resource "aws_instance" "node":
>  │    2: resource "aws_instance" "node" {
>  │
>  ```
>- 原因:  
>  - 老师的代码设定了aws的 region (法兰克福) .  
>  - 而自己的代码为了方便看直接把 region这一部分删掉了 ,   
> region 使用的是 aws-cli 的默认值 也就是东京
>  - 而 ami 镜像是跟 region 绑定的, 不同region的ami id也不一样 
>  - 因此找不到ami镜像
>
> 最后重新在aws console上确认了ami后, 执行成功



```

# Create and assosiate an Elastic IP
resource "aws_eip" "eip" {
  instance = aws_instance.node.id
  vpc      = true
}
```
第二部分, 做了一个给 EC2 用的 EIP  
目的: 更方便的在执行apply后查看web server的结果

```
output "ec2_public_ip" {

  value = aws_eip.eip.public_ip
}
```
最后, 将上边的 EIP 的地址直接输出在 console 里

# 执行结果


```
...

Apply complete! Resources: 10 added, 0 changed, 0 destroyed.

Outputs:

ec2_public_ip = "XXX.XXX.XXX.XXX"

```

这时访问结果的ip地址

![](image/section-4-welcome-to-niginx.PNG)


> note-1 :  
这个实验可以发现, 虽然各个 resource 相互参照的部分,  
但 terraform 会自动安排这个 resource 的做成顺序  
并不需要手动去调节

> note-2 :  
做完注意使用 ``` terraform destroy ``` 删掉resource  
ec2 还是要钱的


# 补充 

## 1. AWS认证授权

课程的这部分其实在前边的部分已经记录的很详细了  
terraform 在进行 aws 的认证时会自动的使用 aws-cli 的设定  
使用命令 ``` aws configure list ``` , 能正常显示 key 的相关设定的话,  
在tf文件内的provider设定就可以省略

## 2. depends_on

> 正如前边的例子所展示的  
在编写terraform的tf文件时, 可将各个部分放在不同的文件中  
terraform的provider就会自所有的tf文件整合, 并且分析其中的依赖关系进行部署

但是对于一些隐性的依赖关系, terraform没有办法自动分析出来的  
可在resource中使用 ``` depends_on ``` , 来声明依赖关系

参考文档  
<https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on>

示例: 
```
resource "aws_iam_role" "example" {
  name = "example-role"

  # assume_role_policy is omitted for brevity in this example. Refer to the
  # documentation for aws_iam_role for a complete example.
  assume_role_policy = "..."
}

resource "aws_iam_instance_profile" "example" {
  # Because this expression refers to the role, Terraform can infer
  # automatically that the role must be created first.
  role = aws_iam_role.example.name
}

resource "aws_iam_role_policy" "example" {
  name   = "example"
  role   = aws_iam_role.example.name
  policy = jsonencode({
    "Statement" = [{
      # This policy allows software running on the EC2 instance to
      # access the S3 API.
      "Action" = "s3:*",
      "Effect" = "Allow",
    }],
  })
}

resource "aws_instance" "example" {
  ami           = "ami-a1b2c3d4"
  instance_type = "t2.micro"

  # Terraform can infer from this that the instance profile must
  # be created before the EC2 instance.
  iam_instance_profile = aws_iam_instance_profile.example

  # However, if software running in this EC2 instance needs access
  # to the S3 API in order to boot properly, there is also a "hidden"
  # dependency on the aws_iam_role_policy that Terraform cannot
  # automatically infer, so it must be declared explicitly:
  depends_on = [
    aws_iam_role_policy.example
  ]
}

```

简单的解释一下上边的例子
- 做成的东西:  
  1. 供 ec2 实例使用 aws_iam_role   
  2. 供 aws_iam_role 实例使用 aws_iam_role_policy
  3. 供 ec2 设定时使用的 aws_iam_instance_profile 
  4. 一个 ec2 实例
- 如果没有 ec2 设定中的 depends_on 字段  
  provider分析出的其中的依存关系是下边这样  
    ![](image/section-4-depends-on.png)  
    
    ※ 倒霉就倒霉在这个 role 和 policy 的关系, 是现有 role, 然后才有 policy
- 没有 denpends_on 时的问题  
  生成 ec2 虽然赋予了 role , 但其中的 policy 可能还在制作过程中  
  导致 ec2 的 init 阶段并没有 policy 的相应权限   
  ※ 比方本例中, 假如 ec2 需要在 init 阶段 ( 比如user-data 的设定里 )
  　 使用 s3 相关的 api , 可能会因为没有权限导致error
- 使用 depends_on 的关键字的设定, 就可使 ec2 实例的部署在 policy 做成完以后  
  确保上面的问题不会发生

> 注意:   
文档中还指出, 应尽量避免 depends_on 关键字的使用.  
手动设定依赖关系可能会使 terraform 的执行计划变得特别保守, 
导致整个部署的速度异常缓慢. 
  