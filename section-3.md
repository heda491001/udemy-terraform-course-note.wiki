
　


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


## 备注  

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


