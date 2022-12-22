

# What's Terraform ?
  
* **IaC 工具**   
　[Open source] & [vender agnostic]  
　vender agnostic  
　　-> 使用时用同一套代码可以在各种的云服务商平台上进行部署和管理, 无需另外的单独配置 
* **Single binary complied by GO**   
　Terraform工具本身就是一个整合好的binary文件, 下载即用  
　工具本身使用Go语言开发和编译的  

* Declarative syntax 声明式的语法  
　　(其他的一些工具如k8s也是这种形式)  
　　只需要定义目标状态, 无需定义具体的实现过程(这一部分工具会自动处理)  

* **使用 HCL or JSON 格式定义需要的状态**  
　HCL :  
　　-　HashCorp Configuraton Language  
　　-　是Terraform公司自己做的一种定义格式  


* **Agentless (push mode)**  
无需在其他的平台或者地方安装专门的agent  
但这也意味着平台上无法推送实时的信息回给我们  
所以使用的是从我们这边单向的 push 模式  

# Terraform Core Components

* Terraform executable file
* Configuration files
* Provider plugins
* State data


# First Class Demo  

大致的流程

1. 安装Terroform
2. (服务provider侧的准备), 本次实验中我们准备一个访问AWS的credentials
3. 配置tf文件
4. 执行terrform的命令



## 1. Terraform Install 


### for WINDOWS

两步

1. 下载可执行文件  
  \- 从这里下载, https://www.terraform.io/downloads  
  \- 将下载的exe文件保存到一个合适的位置, 比如 c:\terraform  
2. 添加PATH  
  \- 将刚保存exe的文件夹添加到path

然后直接新打开一个powershell  
输入 terraform version 就可以确认当前的版本  


### for Linux or Mac OS

大体上，两种方法, 不多赘述  

1. 使用yum，apt等软件工具安装
2. 直接下载binary文件，放到/user/local/bin下边


## 2. 准备一个访问AWS的credentials

就不详细配图了, 大致流程

1. 打开aws console, 进入iam
2. 做一个iam user
3. 生成一个这个user的access key和secret access key, 保存备用
4. ※ 注意给iam user添加相应的aws policy, 不然没权限


## 3. 配置tf文件

创建tf文件

main.tf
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
  access_key = "********************"
  secret_key = "********************"
  region     = "eu-central-1"
}

resource "aws_vpc" "vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = "true"
  tags = {
    Name = "my-vpc"
  }
}
```
> 注意: 这里的access_key和secret_key换成刚才AWS的iam user
  


## 4. 执行terrform的命令

初次的执行时, 顺序是:   
　　init -> plan -> apply  
之后修改tf文件后执行变更时, 顺序是:   
　　init -> plan -> apply  
 
### 命令的说明

```terraform init```

>在当前的文件夹下进行初始化  
>　比如，本例中provider使用的AWS，  
>　那么init阶段就会当前路径下创建.terraform并下载相应的插件到当前文件夹的   


```terraform plan```

> 相当于dry-run，显示变更的内容  
> 　首次运行时，有些信息是会显示的，有些则会显示known after apply  
> 对于不是首次运行的时候  
> 　会对比本地的status文件和当前的.tf文件的差分，显示变更的内容  


```terraform apply```

> 实施变更前  
> 　会先显示一次plan的结果(实际上应该就是执行了一次plan)，输入yes确认后执行变更  
> 　如果plan的结果发现并没有发生差分，则不会提示继续实施变更     
> 除了使用provider的插件实施变更以外  
> 　如果本地没有，则会成一个status文件；如果已经有，则会更新  
> 　　terraform.tfstate  



```terraform destroy```

> 删除当前定义的内容


### 执行后的文件夹构成

执行前应该是只有一个main.tf的文件  
全部执行后现在的文件夹构成  

```
$ find -type f
./.terraform/providers/registry.terraform.io/hashicorp/aws/4.41.0/linux_amd64/terraform-provider-aws_v4.41.0_x5
./.terraform.lock.hcl
./main.tf
./terraform.tfstate
```

* __./.terraform__
前边已经提到过，此路径存访的是需要的provider的插件等等terraform的文件  
在执行 ```terraform init``` 的阶段自动创建  

> __关于手动设定 .terraform 的路径__  
 此provider的路径也是可以手动设定的, 并不一定是要每次都下载  
　※ 比如proj比较多, 每个文件都下一边provider的插件就有点傻  
设定方法:   
　通过系统的环境变量 TF_DATA_DIR 来指定  
　详情参考:   
　　https://developer.hashicorp.com/terraform/cli/config/environment-variables#tf_data_dir

- __.terraform.lock.hcl__  
存访的是当前使用的provider的版本信息等等  
在执行 ```terraform init``` 的阶段自动创建   

- __./terraform.tfstate__  
存放了我们执行结果的status信息  
plan时候对比的drift情况时候可能就是参考的这个文件  
会在执行apply后生成

## 其他常用命令

除了之前的练习使用的 init / plan / apply / destroy  

-> [主要的命令说明](#命令的说明)

介绍2个的常用命令

```terraform fmt```  
整理我们所写的 .tf 文件的格式, 比如空格和对齐等等

```terraform validate```  
检查 .tf 文件的文法错误  
比如  
　某个变量应该是boolean型但是文件里设定却是字符串  
　执行validate就会检查出这个地方的文法错误

# .tf 文件组织

terraform会自动执行所有的 .tf 文件,  
并且会自动的分析相互间的依赖关系

比如  
　　我们可以将刚才的main.tf拆开变成如下两个文件
　　对terraform执行并没有任何影响

provider.tf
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
  access_key = "********************"
  secret_key = "********************"
  region     = "eu-central-1"
}
```

vpc.tf
```
resource "aws_vpc" "vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = "true"
  tags = {
    Name = "my-vpc"
  }
}
```

> 这对于proj较大, 管理的resource较多情况时会非常有用

# provider 补充说明

## provider的列表

provider的一览:  
<https://registry.terraform.io/browse/providers>  

![](https://github.com/heda491001/udemy-terraform-course-note.wiki/blob/master/image/section-2/terraform-provider-register-list.png)

> provider除了常用的cloud提供商, 还支持k8s  

> provider可以分为3个级别tier  
> \-  Officials :  
> 　　官方提供的provider, 由hashicorp管理维护  
> 　　比如: AWS, Azure, GCP 等  
> \-  Partner :   
> 　　(经认定的)第三方partner机构组织提供和维护  
> 　　比如: 阿里云, Oracle 等等  
> \-  Community :  
> 　　一般的机构或个人提供和维护  
> 
> ※ 详情可以参考这里  
> <https://developer.hashicorp.com/terraform/registry/providers#provider-tiers-namespaces>  
> 

## .tf文件中设定多个provider

我们可以同时使用多种的provider  
比如: 

```
...

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0.1"
    }
  }

  required_version = ">= 1.2.0"
}

...

```

# 关于 .terraform.lock.hcl 文件

前面已经提到过, 在执行 ```terraform init``` 之后,  会自动生成该文件  
其中主要保存了, 前的版本号和用于验证文件版本的一些hash值  

例如, 上一节中的例子执行后的结果
```
provider "registry.terraform.io/hashicorp/aws" {
  version     = "4.41.0"
  constraints = "~> 4.16"
  hashes = [
    "h1:3qxx4z....",
    "zh:0be9c4....",
    ...
  ]
}

provider "registry.terraform.io/hashicorp/tls" {
  version     = "4.0.4"
  constraints = "~> 4.0.1"
  hashes = [ ...
  ]
}
```

## provider的版本控制(考点)

之前的例子
```
...
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # 这里 version 设定provider的版本 
      version = "~> 4.16"
    }

...
```

也可以像下边这样, 同时设定多个条件  

```version = ">= 1.2.0, < 2.0.0"```  

注意:  
　在指定的区间里, 总会选择最新的版本  

官方doc  
<https://developer.hashicorp.com/terraform/language/expressions/version-constraints#version-constraint-syntax>  

关于version设定值里的运算符号 :  
\# 下边这段直接抄doc原文了

- = (或 不带任何运算符) :   
　直接指定特定的版本号, 不能与其他运算符同时用

- != :  
　除外特定的版本

- \>, >=, <, <= :  
　版本号在大于或小于指定值的版本  
　大于: 更新的版本, 小于: 更旧的版本

- ~> :  
　※ 初见这个符号简直坑炸  
　说明:  
　　包含2个方面    
　　　1 - 比指定的版本更新    
　　　2 - 只能增加最右边的小版本号  
　比如:  
　　provider 有版本1.0.5 , 1.0.10 和 1.1.0   
　　条件 ~> 1.0.4   
　　　指的就只是 1.0.5 和 1.0.10 , 而不包括 1.1.0  
　因为  
　　1.0.5 和 1.0.10   
　　　比 1.0.4 版本更新,   
　　　但前两位的大版本依然是1.0.*  
　　1.1.0  
　　　虽然也比版本1.0.4更新,   
　　　但前边的大版本已经1.1.* , 比更新前1.0.更大  
>doc原文:  
Allows only the rightmost version component to increment. For example, to allow new patch releases within a specific minor release, use the full version number: ~> 1.0.4 will allow installation of 1.0.5 and 1.0.10 but not 1.1.0. This is usually called the pessimistic constraint operator.

　
　