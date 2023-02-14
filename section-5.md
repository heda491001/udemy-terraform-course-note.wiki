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






# Functions

在tf文件中,可以使用一些由terraform提供函数,  
让tf文件的定义更为灵活, 方便  

\[官方文档\]  
https://www.terraform.io/language/functions

下面列举几类常见的function  
※ 以下在演示时会使用``` terraform console``` 进入交互式界面进行演示

## Numeric 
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

## String 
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

## Collection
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

## IP Network
- ```cidrsubnet(prefix, newbits, netnum)```  
　


File system: file(path)

${path.module}

templatefile(filename, map)
read file as a template and replace with k-v in map



user_data= file(" setup.sh)



Type Conversion: toset()

