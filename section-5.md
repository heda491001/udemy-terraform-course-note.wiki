# Overview

本章大致结构如下

- Looping
    - count (integer)
    - for each (map or set)
- Functions
- Expressions
- alias: Multiple Provider Configurations

> 对于 tf 文件内也可以做一定程度的编程  
比如常见的循环 , 判断 , 和一些函数的使用

# Looping - 循环

## Count

基于数字的循环  

直接上例子:   
[count.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section5-Functions-and-Looping/count.tf)

用 count 的方式定义了两个 aws_vpc  
- cidr 分别是 10.0.0.0/16 和 10.1.0.0/16
- tag设定中名字分别 terraform-vpc-0 和 terraform-vpc-0
> 其实相当于定义了一个 aws_vpc 的数组  
> 注意循环是从 count.index=0 开始计数的
```
resource "aws_vpc" "vpc" {

  count                = 2
  cidr_block           = "10.${count.index}.0.0/16"
  enable_dns_hostnames = var.enable_dns_hostnames
  tags                 = {
    Name = "terraform-vpc-${count.index}"
  }
}
```
再其他 resource 参照上边的 vpc 时也是类似于数组的用法
比如下边的 subnet 定义
```
output "vpc_id" {
  value = aws_vpc.vpc[0].id
}
```

> 基于count的循环, 只能满足有模板项目差分不大的情况.   
比如像上边这种, 同一个模板, 做两个VPC :   
　　模板之间差别只有cidr地址, 还是挨着的  
　　名字的差别也是直接用数字区分  
对于相对复杂的一些, 还是使用下边这种For_Each的方式

## For_Each

这里的 for each 的意思和一般的编程语言类似, 也是指遍历某个数组/集合的元素  
具体到 .tf 文件中, 可以被遍历的就是 List/Tuple 和 Map/Object

> ※ List/Tuple 和 Map/Object 的相关内容可以参考之前那的章节  

例:  
[for_each.tf](https://github.com/heda491001/udemy-terraform-course-note/blob/main/section5-Functions-and-Looping/for_each.tf)


## Functions

在terraform的模板中可以使用一些提供给我们的函数  

\[官方文档\]  
https://www.terraform.io/language/functions

下面列举几类常见的function  
※ 以下在演示时会使用``` terraform console``` 进入交互式界面进行演示

常见的函数:  

Numeric:  
- ```min( args1 , args2 , args3 ..... )```  
  　Returns the smallest number from the set.
- ```max( args1 , args2 , args3 ..... )```
  　Returns the greatest number from the set.

使用例
```
> min(12, 23, 1, 30)
1
> max(12, 54, 3)
54
```

String:   
- ```lower(string)```  
  　lower converts all cased letters in the given string to lowercase.
- ```upper(string)```  
  　converts letters in a string to uppercase
- ```join(separator, list)```  
　produces a string by concatenating together all elements of a given list of strings with the given delimiter.
- ```split(separator, string)```  
　produces a list by dividing a given string at all occurrences of a given separator.
- ```regex(pattern, string)```  
　applies a regular expression to a string and returns the matching substrings.

使用例
```
> lower("HELLO")
hello

> upper("hello")
HELLO

> join(", ", ["foo", "bar", "baz"])
foo, bar, baz

> split(",", "foo,bar,baz")
[
  "foo",
  "bar",
  "baz",
]

> regex("(\\d\\d\\d\\d)-(\\d\\d)-(\\d\\d)", "2019-02-01")
[
  "2019",
  "02",
  "01",
]
```

Collection:  
- ```lookup(map, key, default)```  
　lookup retrieves the value of a single element from a map, given its key.   
　If the given key does not exist, the given default value is returned instead.

- ```merge(map1, map2)```  
　merge takes an arbitrary number of maps or objects, and returns a single map or object  
　that contains a merged set of elements from all arguments.

使用例
```
> lookup({a="ay", b="bee"}, "a", "what?")
ay
> lookup({a="ay", b="bee"}, "c", "what?")
what?

> merge({a="b", c="d"}, {e="f", c="z"})
{
  "a" = "b"
  "c" = "z"
  "e" = "f"
}
```

IP Network: 
- cidrsubnet(prefix, newbits, netnum)  
求一个主网的subnet的ip范围的CIDR  
其中
  - prefix :   
　前缀 , 也就是主网的CIDR
  - newbits :   
　子网的ip多少位(bit)的空间, 比方prefix是 /16 , newbits是4, 那么子网就是 /20
  - netnum :   
　表示第几个子网, 这个和数组类似, 是从0开始数的  
　当然这个不能超过newbits所决定的子网个数限制
　比如  
　　prefix是 /24 , newbits是4, 那么子网就是 /28 ,  
　　子网的个数就不能超过 : 2^(32-28)-1 = 15


```
> cidrsubnet("172.16.0.0/12", 4, 2)
172.18.0.0/16
> cidrsubnet("10.1.2.0/24", 4, 15)
10.1.2.240/28
> cidrsubnet("fd00:fd12:3456:7890::/56", 16, 162)
fd00:fd12:3456:7800:a200::/72
```

File system: 
- file(path)  
  　　读取path路径指定的文件作为内容  
  > 常用的方法是下边这样, ${path.module}指当前路径, 是执行时terraform默认提供给我们的变量  
  ```
  > file("${path.module}/hello.txt")
  Hello World
  ```
  > 用法:  
  　　比如之前的ec2的模板中, 我们可以把user_data(也就是初始化执行的bash命令)  
  　　保存在一个单独的文件中, 然后再tf的模板中使用file函数来读取这个文件
- templatefile(path, vars)
  　　还是读取文件, 但是将内容视为模板, 并根据vars提供的map来惊醒变量的替换  
  　　比如, 有下边这个模板文件 backends.tftpl 
  ```
  %{ for addr, port in ip_addrs ~}
  backend ${addr}:${port}
  %{ endfor ~}
  ```
  　　在使用templatefile时像下边这样 ,  就可以达到变量替换的目的
  ```
  > templatefile("${path.module}/backends.tftpl", { port = 8080, ip_addrs = ["10.0.0.1", "10.0.0.2"] })
  backend 10.0.0.1:8080
  backend 10.0.0.2:8080
  ```

Type Conversion: 
- toset()  
  　输入转化为set, 可以删除重复的元素
  ```
  > toset(["c", "b", "b"])
  [
    "b",
    "c",
  ]
  ```
- tonumber()  
  　将输入强制转化为数字
  ```
  > tonumber(1)
  1
  > tonumber("1")
  1
  > tonumber(null)
  null
  > tonumber("no")
  Error: Invalid function argument

  Invalid value for "v" parameter: cannot convert "no" to number: string must be
  a decimal representation of a number.
  ```


## Expressions

两种
- for 循环
- condition , 也就是 if 判断

Q: 那么跟之前的for_each的区别是什么呢?  
A: 之前的for_each, 使用按照一定的模板, 来批量的定义resource .  
\\而这里的for循环, 是对变量内容的操作 . 

比如有list, aws_regions
```
> var.aws_regions
tolist([
"eu-central-1",
"us-east-1",
"us-east-2",
])
```
可以像下边这样, 使用for循环对变量内容进行转换, 生成新的变量
```
> {for s in var.aws_regions : s => upper(s)}
{
"eu-central-1" = "EU-CENTRAL-1"
"us-east-1" = "US-EAST-1"
"us-east-2" = "US-EAST-2"
}

> [for i, v in var.aws_regions : "${i} is ${v}"]
[
"0 is eu-central-1",
"1 is us-east-1",
"2 is us-east-2",
]
```

condition的例子:  
定义一个variable
```
variable "users" {
  type = map(object({
    is_admin = bool
    name     = string
  }))
  default = {
    "admin" = {
      is_admin = true
      name     = "admin"
    }
    "user" = {
      is_admin = false
      name     = "user"
    }
  }
}

locals {
  admin_users = {
    for name, user in var.users : name => user
    if user.is_admin
  }
  regular_users = {
    for name, user in var.users : name => user
    if !user.is_admin
  }
}
```

- 变量users
  - 类型是object的map  
  - 默认值有两个元素, 一个 admin , 一个 user

- 本地环境变量locals中
  - 两个元素, admin_users 和 regular_users
  - admin_users是用for循环

执行结果

```
> var.users
tomap({
  "admin" = {
    "is_admin" = true
    "name" = "admin"
  }
  "user" = {
    "is_admin" = false
    "name" = "user"
  }
})
> local.admin_users
{
  "admin" = {
    "is_admin" = true
    "name" = "admin"
  }
}
> local.regular_users
{
  "user" = {
    "is_admin" = false
    "name" = "user"
  }
}
>
```


## alias

> Multiple Provider Configurations

参考下边的链接  
https://www.terraform.io/language/providers/configuration#alias-multiple-provider-configurations

在provider里可以指定的一些相关配置，但是如果有多个provider的配置时（比如要在不同的region里创建资源）
可以使用 ``alias`` 可以让我们在一个provider里配置多个不同的provider，比如下面的例子：

```
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "us-west-2"
  region = "us-west-2"
}

resource "aws_vpc" "vpc1" {
  provider = aws.us-west-2
  cidr_block           = "10.1.0.0/16"
  enable_dns_hostnames = true
  tags                 = {
    Name = "terraform-vpc1"
  }
}

resource "aws_vpc" "vpc2" {

  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags                 = {
    Name = "terraform-vpc2"
  }
}
```

> 想在us-west-2里创建资源vpc1，我们就可以在resource里指定provider为 aws.us-west-2，这样就可以在us-west-2里创建资源了.  
vpc2并没有指定provider，所以默认使用的是第一个provider，也就是us-east-1。
