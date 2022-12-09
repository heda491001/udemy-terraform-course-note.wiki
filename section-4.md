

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

