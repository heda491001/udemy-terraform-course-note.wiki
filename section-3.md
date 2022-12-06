
　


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
  注意:  
  当类型不一致时会进行类型转换
  [Collections-Types-map-2.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/master/section3-Variables-and-Outputs/Collections-Types-map-2.tf)
  ```
  variable "student1" {
    type        = map(string)     // 类型设定为string
    description = "student information"
    default = {
      name = "xxxx"
      age  = 20                   // 实际默认赋值为int型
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
  
### Structural Types