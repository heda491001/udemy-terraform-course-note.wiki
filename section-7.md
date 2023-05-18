

# Terraform state

**State**
- 同过terraform生成的 infra 和设定, 即当前的状态
- 比如  
　在实施``terraform apply``的时候,   
　实际上是将``plan``的结果, 与state的内容进行diff  
　然后对差分部分进行变更



**Backends**
- 保存state的地方, 以json文件的的方式
- 两种方式, 本地(local)或者远程(remote)

## local state
默认情况下，Terraform会将状态保存本地，文件的名称是 terraform.tfstate。
local state的文件和存储位置是可以修改的

```
terraform {
   backend "local" {
      path = "relative/path/to/terraform.tfstate"
   }
}
```
## remote state

现实的生产环境中, terraform的管理肯定是多人协作的, 这时将state储存在本地将会有诸多问题.  
因此需要将state文件保存在远程与其他member共有

terraform也提供了多种形式来保存, 包括
- Terraform Cloud
- HashiCorp Consul
- Amazon S3
- Azure Blob Storage
- Google Cloud Storage
- Alibaba Cloud OSS
- more ...

## lock
当我们使用remote来作为state的backends时, 当然会涉及到同时跟新state造成的冲突这个问题.  
terraform给我提供了一个``lock``的功能, 但是这个不是必须的

原理就和其他的文件系统类似  
就是在执行``apply``等造成实际的state更新时,  
锁定remote的状态文件, 更新后再释放.

# 常用命令

terraform除了直接查看保存state的文件,   
terraform也提供了一系列的命令用来查看state

> 基本上state相关的命令都是 ``terraform state xxxx``这种形式,  
> 可以使用``terraform state help``来查看帮助
> ```
> $ terraform state help
> Usage: terraform [global options] state <subcommand> [options] [args]
> 
>   This command has subcommands for advanced state management.
> 
>   These subcommands can be used to slice and dice the Terraform state.
>   This is sometimes necessary in advanced cases. For your safety, all
>   state management commands that modify the state create a timestamped
>   backup of the state prior to making modifications.
> 
>   The structure and output of the commands is specifically tailored to work
>   well with the common Unix utilities such as grep, awk, etc. We recommend
>   using those tools to perform more advanced state tasks.
> 
> Subcommands:
>     list                List resources in the state
>     mv                  Move an item in the state
>     pull                Pull current state and output to stdout
>     push                Update remote state from a local state file
>     replace-provider    Replace provider in the state
>     rm                  Remove instances from the state
>     show                Show a resource in the state
> ```


基本上就是上边help列出来的这些

# local state 演示

在apply示例[local](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section7-state/local/)的内容之后, 可以看到同路径下已经生成了 terraform.tfstate 文件

- 执行 ``list``  
  会列出当前所生成的resource的id
  ```
  $ terraform state list
  aws_vpc.vpc
  ```
- 执行 ``show aws_vpc.vpc``  
  就会显示刚才生成的vpc的具体信息  
  ```
  $ terraform state show aws_vpc.vpc
  # aws_vpc.vpc:
  resource "aws_vpc" "vpc" {
      arn                                  = "arn:aws:ec2:ap-northeast-1:xxxxxx:vpc/vpc-xxxxx"    
      assign_generated_ipv6_cidr_block     = false
      cidr_block                           = "10.0.0.0/16"
      default_network_acl_id               = "acl-xxxxx"
      default_route_table_id               = "rtb-xxxxx"
      default_security_group_id            = "sg-xxxxx"
      dhcp_options_id                      = "dopt-xxxxx"
      enable_classiclink                   = false
      enable_classiclink_dns_support       = false
      enable_dns_hostnames                 = true
      enable_dns_support                   = true
      enable_network_address_usage_metrics = false
      id                                   = "vpc-xxxxx"
      instance_tenancy                     = "default"
      ipv6_netmask_length                  = 0
      main_route_table_id                  = "rtb-xxxxx"
      owner_id                             = "xxxxx"
      tags                                 = {
          "Name" = "terraform-vpc"
      }
      tags_all                             = {
          "Name" = "terraform-vpc"
      }
  }
  ```
  
# remote state 演示

> 本示例将会使用 aws-s3 作为backend  
> 在运行示例之前, 用来保存state文件的 s3 bucket 需要事先做成   
> 使用 s3 作为 backend 并不意味着 terraform 会自动的帮我们生成一个bucket用来保存state
> 这里做成bucket时候可以直接使用默认设定(不开启public access也可以)

如何配置s3作为backends, 可以参考下边的官方文档  
https://developer.hashicorp.com/terraform/language/settings/backends/s3

将下边的部分添加到刚才的local代码中
```
terraform {
  backend "s3" {
    bucket = "mybucket"         # bucket的名字
    key    = "path/to/my/key"   # 文件的路径
    region = "us-east-1"        # region
  }
}
```
> 注意 : 在backends的设定中, 不能使用variable, 必须直接给值


然后, 再次执行``init`` , 就会提示我们, 本地有state, 问需不需要migrate
```
terraform init

Initializing the backend...
Do you want to copy existing state to the new backend?
  Pre-existing state was found while migrating the previous "local" backend to the
  newly configured "s3" backend. No existing state was found in the newly
  configured "s3" backend. Do you want to copy this state to the new "s3"
  backend? Enter "yes" to copy and "no" to start with an empty state.

  Enter a value:
```

选 yes , 设定完成, 这时可以在s3的bucket中看到当前的state文件已经被自动的迁移上去
```
Enter a value: yes


Successfully configured the backend "s3"! Terraform will automatically
use this backend unless the backend configuration changes.

Initializing provider plugins...
- Reusing previous version of hashicorp/aws from the dependency lock file
- Using previously-installed hashicorp/aws v4.67.0

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
```

然后执行 ``destory`` 可以看到s3上的文件的state会被清空  
(本地文件的话会直接变成空文件, 远程的会像下边这样, 保留一些内容, 但是没有具体的resource)
```
{
  "version": 4,
  "terraform_version": "1.3.4",
  "serial": 1,
  "lineage": "xxxxxxxx",
  "outputs": {},
  "resources": [],
  "check_results": null
}
```



<!-- 
# What is a module?  
Module可以理解成Python里的library或者模块，主要是为了代码重用和防止重新造轮子。


> Module可以是本地的，也可以是远程的。
> - 远程module可以在https://registry.terraform.io/browse/modules 查看下载
> - 远程module会在引用时，通过terraform init下载到本地。
> - 远程module需要指定版本
> - 本地的module需要指定路径

> Structure  
> 和“函数”类似，输入->函数体->输出。   
> - input  
>   　在使用module时传入的变量  
>   　具体的做法是:   
>   　　- 在module内先定义variable, 并在resource中使用  
>   　　- 在引用module是, 替换掉这个variable的值, 来实现input
> - resources  
>   　使用module实际生成的一些resource
> - output  
>   　生成资源后的一些信息可以output出来, 以供引用时后续使用


# 定义和使用本地的module



完整的demo代码参考这里  
https://github.com/heda491001/udemy-terraform-course-note/blob/main/section6-module/demo-1

## 定义 

> 之前说过terraform的规则是 "文件夹下边的所有.tf文件, 回合并成一个大文件"  
> 相应的, module在定义时, module的名字是所在路径的名字

module的定义部分  
./demo-1/module/vpc

三个文件: 
- input的部分的 [variable.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section6-module/demo-1/module/vpc/variable.tf)  
  ```
  variable "aws_vpc_cidr_block" {
  type    = string
  default = "10.0.0.0/16"
  }
  ```
  
- resource部分的 [main.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section6-module/demo-1/module/vpc/main.tf)  
  ```
  # create vpc
  resource "aws_vpc" "my_vpc" {
    cidr_block           = var.aws_vpc_cidr_block
    instance_tenancy     = "default"
    enable_dns_hostnames = true
  }

  # Create a Subnet
  resource "aws_subnet" "my_subnet" {
    vpc_id     = aws_vpc.my_vpc.id
    cidr_block = cidrsubnet(var.aws_vpc_cidr_block, 8, 1)
  }

  # internet gateway
  resource "aws_internet_gateway" "my_internet_gateway" {
    vpc_id = aws_vpc.my_vpc.id

  }
  ```

- output部分的 [outputs.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section6-module/demo-1/module/vpc/outputs.tf) 
  ```
  output "id" {
      value = aws_vpc.my_vpc.id
  }
  ```


## 本地创建和使用module
[network.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section6-module/demo-1/network.tf)

```
# 导入一个module "my_vpc"
module "my_vpc" {

  # module的文件路径 , 用source指定
  source = "./modules/vpc"

  # 将module中aws_vpc_cidr_block , 
  # 设置为了变量 var.aws_vpc_cidr_block 的值 ,也就是input
  aws_vpc_cidr_block = var.aws_vpc_cidr_block
}

# 同样的模板再做一个 "my_vpc_2"
module "my_vpc_2" {
  source = "./modules/vpc"
  
  # 当然也可直接指定值
  aws_vpc_cidr_block = "10.1.0.0/16"
}

output "vpc_id" {

  # 引用module的output时, 像下边这样 module.[module_name].[output_name]
  value = module.my_vpc.id
}
```

## 下载和使用远程的module

可以在terraform的registry中查看一些可用的module  
[link]  
https://registry.terraform.io/


比如, 在registry上可以搜索到aws vpc 的 module  
　- 这里有的module的相关说明，  
　- 包括可以使用的 input / output , 生成的resource
![](image/section-6-aws-vpc-module.png)

最基本的使用例子也即图片中的 ``Provision Instructions``

下面是一个更实际的例子 , 创建一个vpc

[network.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section6-module/demo-2/network.tf)

``` terraform
module "vpc" {

  # 使用时resource像下边这样, 如果不确定可以参考上边registry网页上的示例
  source  = "terraform-aws-modules/vpc/aws"
  version = ">= 3.14.2"

  # 接下来就是相关的 input , 详情可以参考registry网页上的说明

  name           = "my-vpc"                             # vpc名字
  cidr           = "10.0.0.0/16"                        # vpc的cidr地址范围
  azs            = ["eu-central-1a"]                    # 在哪个 az
  public_subnets = [cidrsubnet("10.0.0.0/16" , 8, 1)]   # 子网的cidr
  create_igw = true                                     # 要不要internet gateway

  manage_default_security_group  = true                         # sg的设定
  default_security_group_egress  = var.aws_sg_egress_rules      # sg的出规则
  default_security_group_ingress = var.aws_sg_ingress_rules     # sg的进规则
}

output "vpc_public_subnets" {
  
  # 使用想要调用输出时, 可以像下边这样
  value = module.vpc.public_subnets[0]
}

# SG使用的ingress和egress的参数, 保存在var里边了

variable "aws_sg_ingress_rules" {
  type = list(map(string))
  default = [
    {
      from_port   = 80
      to_port     = 80
      protocol    = "tcp"
      cidr_blocks = "0.0.0.0/0"
    },
    {
      from_port   = 22
      to_port     = 22
      protocol    = "tcp"
      cidr_blocks = "0.0.0.0/0"
    }
  ]
}

variable "aws_sg_egress_rules" {
  type = list(map(string))
  default = [
    {
      from_port   = 0
      to_port     = 0
      protocol    = -1
      cidr_blocks = "0.0.0.0/0"
    }
  ]
}
```

> 先执行 ``terraform init`` , 这时terraform会下载需要的module  
> 下载的module会保存到 .terraform/modules的下面, 在本地可以直接查看其源代码  
> ![](image/section-6-module-initial.png)

## Pulich Module

自己发布一个module到terraform的上去, 还是有一些要求的

参考下边  
https://www.terraform.io/registry/modules/publish


how to
- 要有一个github账号
- github上按规定的命名格式, 创建一个repo
- repo里放置module的文件代码, 文件结构也有一些要求
  - 参考 https://www.terraform.io/language/modules/develop/structure
  - 要包含文件
    - main.tf
    - variables.tf
    - outputs.tf
    - README.md
    - LICENSE
    - .gitignore
  - 最小的要求文件大概是这样的   
    ```
    $ tree minimal-module/
    .
    ├── README.md
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ```
- repo的文件准备好之后, 在github上release一个版本
- 然后在terraform的registry网站上, 使用github账户登录
- 发布module , 选择刚才的 github repo

> 发布完之后就可以在registry中搜索到
> 页面上的readme, input 和 output 会根据github上代码的内容自动生成 -->
