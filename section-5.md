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