
　


# Variable

官方的doc  
<https://www.terraform.io/language/values/variables>


简单的例子

[section3/demo.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/demo.tf#L8)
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

我们可以使用  
terraform console 去测试variable.  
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

[section3/Primitive-Types.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Primitive-Types.tf)

```
variable "aws_secret_key" {
  type        = string
  description = "aws secret key"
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




### Structural Types