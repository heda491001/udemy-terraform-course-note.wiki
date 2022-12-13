
　


# Variable

官方的doc  
<https://www.terraform.io/language/values/variables>


简单的例子

[section3/demo.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/demo.tf)
```
variable "name_label" {

  type = string           // 类型(必须)
  description = "value"   // 说明(可选)
  default = "value"       // 默认值(可选)
  sensitive = true        // 是否为敏感信息(可选) , 若是, 则一些输出在打印信息时会masking掉

}
```

使用的时候：  
var.<name_label>

我们可以使用下面的 terraform console 去测试variable.  
移动到有tf文件的路径下, 执行 ```terraform console``` 命令   
进入交互式的console后, 直接执行var.<name_label>就可以看到结果   
官方doc:  
<https://www.terraform.io/cli/commands/console>



## 数据类型 / Data Types

官方的doc地址 :   
<https://www.terraform.io/language/expressions/types>

总体上分为3大类
- Primitive Types
- Collections Types
- Structural Types


### Primitive Types
最基础的类型, 其中包括: 

- String
- number
- boolean

这三种就不细说了, 就是程序中常见的基本类型  
例子: 

[Primitive-Types.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Primitive-Types.tf)

```
variable "aws_secret_key" {
  type        = string
  description = "aws secret key"
  sensitive   = true
}

variable "aws_access_key" {
  type        = string
  description = "aws access key"
  sensitive   = true
}

variable "enable_dns_hostnames" {
  type        = bool
  description = "enable dns hostname"
  default     = true
}

variable "volume_size" {
  type        = number
  description = "volume size in gibibytes"
  default     = 10
}
```

### Collections Types

字面意思 -> 集合类, 包括两种
- list
- map

下面分别详细说明  

- LIST:  
  简言之就是数组  
  所以list里的所有数据的数据类型必须是一样的，  
  比如 list(string), list(number)

  示例: 
  [Collections-Types-list.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Collections-Types-list.tf)

  ```
  variable "aws_regions" {

    type = list(string)

    description = "Region to use for AWS"

    default = ["us-east-1", "us-east-2", "us-west-1", "us-west-2"]

  }
  ```
  
  使用方法: var.\<name_labe\>\[\<index\>\]

  ```
  > var.aws_regions
  tolist([
    "eu-central-1",
    "us-east-1",
    "us-east-2",
  ])
  > var.aws_regions[1]
  "us-east-1"
  > var.aws_regions[0]
  "eu-central-1"
  ```

- map  
  其实类似与java等中的map类  
  key-value形式的集合  
  和list一样也要求所有的value的数据类型一致  
  示例:  
  [Collections-Types-map.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Collections-Types-map.tf)
  ```
  variable "aws_instance_sizes" {
    type        = map(string)
    description = "instance sizes"
    default = {

      small  = "t2.micro"
      medium = "t2.small"
      large  = "t2.large"
    }
  }
  ```
  两种使用方式: 
  - var.<name_label>.<key_name> 
  - var.<name_label>["key_name"]

  示例:  
  ```
  > var.aws_instance_sizes
  tomap({
    "large" = "t2.large"
    "medium" = "t2.small"
    "small" = "t2.micro"
  })

  > var.aws_instance_sizes.large
  "t2.large"

  > var.aws_instance_sizes["large"]
  "t2.large"
  ```
  
### Structural Types

※ 可以说是和collection类型可以说是形成一一对应的关系  
　 只是前面的collection有类型要求, 而Strectural没有类型要求  
　 包含以下两类

- Tuple  
  对应List，不同之处是Tuple里的数据元素可以是不同的数据类型  
  [Structural-Types-tuple.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Structural-Types-tuple.tf)
  ```
  variable "tuple_test" {

    type = tuple([string, number , string])

    description = "tuple test"

    default = ["a", 15, true]

  }
  ```
  使用方法和list是完全一样的  
  ```
  > var.tuple_test
  [
    "a",
    15,
    true,
  ]
  > var.tuple_test[0]
  "a"
  > var.tuple_test[1]
  15
  > var.tuple_test[2]
  true
  >
  ```

- Object  
  对应Map，但是数值的类型可以不同  
  [Structural-Types-object.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Structural-Types-object.tf)
  ```
  variable "db_port" {
    type = object({
      external = number
      internal = number
      protocol = string
    })

    default = {
      external = 5432
      internal = 5433
      protocol = "tcp"
    }

  }
  ```
  同样, object的使用方法和map是完全一样的
  ```
  > var.db_port
  {
    "external" = 5432
    "internal" = 5433
    "protocol" = "tcp"
  }
  > var.db_port.external
  5432
  > var.db_port["internal"]
  5433
  ```


### 备注  

- 当类型不一致时会进行类型转换  
    比如:   
    [Collections-Types-map-2.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Collections-Types-map-2.tf)
    ```
    variable "student1" {
      type        = map(string)     // 类型设定为string
      description = "student information"
      default = {
        name = "xxxx"
        age  = 20                   // 实际默认赋值为number型
      }
    }
    ```
    查看结果:  
    age被转化为string型
    ```
    > var.student1
    tomap({
      "age" = "20"
      "name" = "xxxx"
    })
    > var.student1.age
    "20"
    ```
- 关于 list/map 中项目的类型指定的省略
  - 也可以不强制指定其中项目的类型  
    比如:  
    [Collections-Types-map-3.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Collections-Types-map-3.tf)
    ```
    variable "student2" {
      type        = map
      description = "student information"
      default = {
        name = "xxxx"
        age  = 20
        flag = true
      }
    }
    ```
  - 这时 list/map 会自动选定项目的类型  
    其规则是:  
    　　对于default的值
    1. 如果所有项目的都是统一类型, 则会变成对应类型的list/map  
    2. 如果项目中有string, 那么list/map会变成string类型, 其他的项目也都被自动转换成string  
    比如上边的例子 student2  
    age和flag虽然默认值分别是number和Boolean,   
    但因为name是string型, age和flag全部自动转成string
        ```
        > var.student2
        tomap({
          "age" = "20"
          "flag" = "true"
          "name" = "xxxx"
        })
        ```
    3. 如果项目是number和boolean混杂, 会直接报错


## var的赋值

当然除了前边提到的, 可以在定义var的时候设定一个默认值  
还有以下几种方式, 可以在```terraform apply```或```terraform plan```的执行阶段进行赋值 

### 变量赋值的方式
- __环境变量__   
环境变量中, 以"TF_VAR_"开头的变量会在terraform命令执行时加载, 比如:   
  linux
  ```
  export TF_VAR_aws_access_key=xxxxxxxxxxxxxxxx
  export TF_VAR_aws_secret_key=xxxxxxxxxxxxxxxx
  ```
  windows powershell
  ```
  $env:TF_VAR_aws_access_key="xxxxxxxxxxxxxxxx"
  $env:TF_VAR_aws_secret_key="xxxxxxxxxxxxxxxx"
  ```

- __var数据文件__    
如果执行的路径下, 以下文件名中的数据将被自动加载  
  > terraform.tfvars  
  terraform.tfvars.json  
  .auto.tfvars  
  .auto.tfvars.json  

  使用例: (terraform.tfvars)
  ```
  aws_access_key="xxxxxxxxxxxxxxxx"
  aws_secret_key="xxxxxxxxxxxxxxxx"
  ```

- __命令行参数指定__  
可以在apply/plan时通过参数 ```-var```指定某变量的值,  
或参数 ```-var-file``` 参数指定前面说的数据文件  
  使用例: 
  ```
  terraform plan -var=aws_access_key="xxxxxxxxx" -var=aws_secret_key="xxxxxxxx"
  ```


### 变量赋值的顺序

变量赋值的顺序如下, 越往后靠后的优先级越高
1. 变量定义时的默认值
2. 环境变量的值
3. 文件 terraform.tfvars 中的设定
4. 文件 terraform.tfvars.json 中的设定
5. 文件 *.auto.tfvars 或 *.auto.tfvars.json 中的值  
※ 有多个文件存在时, 按照文件名的顺序依次赋值
6. 命令行执行参数```-var```和```-var-file```的值,   
※ 有多个存在时, 按照命令行参数传入的顺序依次赋值


###  演示

准备下边的文件 [main.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section3-Variables-and-Outputs/main.tf)  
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

provider "aws" {
  access_key = var.aws_access_key
  secret_key = var.aws_secret_key
  region     = var.aws_regions[0]
}

resource "aws_vpc" "vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = var.enable_dns_hostnames
  tags                 = merge({ Name = "my-vpc-demo" }, local.common_tags)
}

output "vpc_id" {
  value = aws_vpc.vpc.id
}
```
1. 直接执行  ```terraform plan```  
由于没有指定aws使用 ```aws_access_key``` 和 ```aws_secret_key```  
会像下边这样命令行提示输入   
    ```
    $ terraform plan
    var.aws_access_key
      aws access key

      Enter a value: *******************

    var.aws_secret_key
      aws secret key

      Enter a value: *******************

    ....
    (以下略)
    ```
2. 执行命令时通过命令行参数传入变量的值, 运行   
```terraform plan -var='aws_access_key=XXXXXX' -var='aws_secret_key=XXXXXX' ```  
  这时就不再提示输入key
    ```
    $ terraform plan -var='aws_access_key=XXXXXX' -var='aws_secret_key=XXXXXX'

    Terraform used the selected providers to generate the following execution plan. Resource actions are indicated  
    with the following symbols:
      + create

    ....
    (以下略)
    ```

    > 这个地方有点坑, 试了好几次没有成功. 
    > 最终发现不能像官网提示的那样加双引号, 去掉就好了. 
    > 实际原因不详, 不知道是因为key中有特殊符号的原因, 还是别的什么. 

3. 使用变量数据文件  
准备文件 [terraform.tfvars](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section3-Variables-and-Outputs/terraform.tfvars) , 放在当前的运行path下
    ```
    aws_access_key="xxxxxxxxxxxxxxxx"
    aws_secret_key="xxxxxxxxxxxxxxxx"
    ```
    直接执行 ```terraform plan``` , 数据文件 terraform.tfvars 将被自动加载, 因此不需要aws的key
    ```
    $ terraform plan

    Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
      + create

    ....
    (以下略)
    ```

    将文件 terraform.tfvars 名改成 2-terraform.tfvars ,   
    手动指定变量数据文件 , 运行 ```terraform plan -var-file=2-terraform.tfvars```
    ```
    $ terraform plan -var-file=2-terraform.tfvars

    Terraform used the selected providers to generate the following execution plan. Resource actions are indicated  
    with the following symbols:
      + create

    Terraform will perform the following actions:

    ....
    (以下略)
    ```


# Local

可以tf文件中设定一些本地变量来供使用.   
官方文档  
<https://developer.hashicorp.com/terraform/language/values/locals>

> 和Variable相比  
> - Variable是变量, 目的是让我们能更加灵活的使用模板  
> - Local不变量, 目的是除去模板中重复的部分, 让可读性更高, 管理也更清晰

local的定义和使用方法基本类似. 

> ※ 注意  
>　定义时: 　　```locals {  } ```    
>　调用时:　 　```local.<name_label>```

local设定的例子:  
[local.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section3-Variables-and-Outputs/local.tf)
```
locals {
  # Common tags to be assigned to all resources
  common_tags = {
    Company = "example.com"
    Owner   = "test"
  }
}
```
local使用的例子:  
[main.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section3-Variables-and-Outputs/main.tf)  

```

...

resource "aws_vpc" "vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = var.enable_dns_hostnames
  tags                 = merge({ Name = "my-vpc-demo" }, local.common_tags)
}

...

```
> 关于这里使用到的merge语法参见 (预留)


执行结果
```
$ terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated  
with the following symbols:
  + create

...
(略)
...

          + "Name"    = "my-vpc-demo"
          + "Owner"   = "test"
        }
      + tags_all                             = {
          + "Company" = "example.com"
          + "Name"    = "my-vpc-demo"
          + "Owner"   = "test"
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.

...
(略)

```


# Output

## Syntax

对于执行apply以后resouce的一些状态信息,   
我们可以通过Output设定来输出到执行结果  

> ※ 在这一节的阶段虽然只是输出到命令行就结束了, 但之后应该会有像类似cloudformation那样  
　 在许多模板联合使用时, 通过输出一些状态信息来以供其他的模板使用

设定的例子: 
[main.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section3-Variables-and-Outputs/main.tf)  

```
...

output "vpc_id" {
  value = aws_vpc.vpc.id
}

```

执行结果: 

```
$ terraform apply

......

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

vpc_id = "vpc-******************"
```



## 可被Output的Atributes

首先, 存在本地的状态文件 ```terraform.tfstate``` 中保存的项目, 都可以被Output  
除此之外, 还有一些信息并不默认保存在状态文件中, 也是可以被Output   
具体的查看对象resource的文档中, [Attributes Reference] 中即为可Output的内容

比如, 上边例子中创建的 aws_vpc , 就可以查阅下边的文档

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc#attributes-reference



## Sensitive设定

如果Output添加了设定 ```sensitive = true``` ,  
在CLI中执行结果中就不再结果显示其值了    
但是在本地的Terraform state文件中依然可以查看, 参见  
<https://developer.hashicorp.com/terraform/language/values/outputs#sensitive-suppressing-values-in-cli-output>

例如:
```
output "secret" {
  sensitive = true
  value     = "secret"
}
```
执行写过的cli输出: 
```
Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + secret = (sensitive value)
```

