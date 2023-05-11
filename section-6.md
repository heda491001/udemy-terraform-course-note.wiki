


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
> 页面上的readme, input 和 output 会根据github上代码的内容自动生成
