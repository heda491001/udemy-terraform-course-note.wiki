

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
    bucket = "mybucket"            # bucket的名字
    key    = "path/to/my/key"      # 文件的路径
    region = "us-east-1"           # region
　　　　　　　　dynamodb_table = "tablename"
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

# remote state 的锁机制

通过remote来分享state之后, 当然就会有一个更新冲突的问题  
terraform提供的办法是, 可以给state上一个锁, 这样就可以避免多个人同时修改state的问题  
这个锁的状态的保存可以有很多种选择, 这里我们选择AWS DynamoDB来保存锁的状态  

## 演示
首先, 在AWS的DynamoDB中创建一个table, 用来保存锁的状态  
具体的过程略, 参数参考下边的内容  
　Partition key : LockID  
　sort key : none  
　table settings : default

然后, 在刚才的backends的设定中, 添加下边的内容
```
  dynamodb_table = "<刚才创建的table名>"
```

然后执行terraform init, 就会自动的在dynamodb中创建一个lock的状态  
```
$ terraform init
```

> 注意, 如果是直接接着上边的演示做的话, 可能会提示需要merge state  
> 这时按照提示, 执行```terraform init -migrate-state``` 即可

然后, 执行apply, 在确认时候先不要输入yes,  
而是直接打开另一个终端, 执行同样的apply
这时, 会发现第二个apply会被阻塞, 直到第一个apply执行完毕  

第二个apply的输出如下
```
$ terraform apply
terraform apply  
╷
│ Error: Error acquiring the state lock
│ 
│ Error message: ConditionalCheckFailedException: The conditional request failed
│ Lock Info:
│   ID:        xxxxxx-xxxx-xxxx-xxxx-xxxxxx
│   Path:      <state_backend_bucket>/<state_file>
│   Operation: OperationTypeApply
│   Who:       <user_locked_the_state>
│   Version:   1.3.4
│   Created:   2023-07-03 17:48:03.6098849 +0000 UTC
│   Info:      
│ 
│ 
│ Terraform acquires a state lock to protect the state from being written       
│ by multiple users at the same time. Please resolve the issue above and try    
│ again. For most commands, you can disable locking with the "-lock=false"      
│ flag, but this is not recommended.
╵
``` 

> 具体的底层上, lock是如何通过terraform操作的, 这里就不展开了  
> 其实也不用太关心, 能用就可以了


# Consul

除了aws的s3还支持很多其他的backend, 这里介绍一下consul的backend  

> 暂时可以简单的理解为一个hashicorp提供的分布式的ey-value数据库, 可用来保存state的状态.  
> 但其实还是有很多其他的功能的, 这里就不展开了. consul的位置和etcd类似, 但是功能更强大一些.

官网 ↓  
https://developer.hashicorp.com/consul


## 演示


首先, 需要安装consul, 这里直接使用docker镜像来起一个consul的服务

```
$ docker run -d --name=consul-demo -p 8500:8500 consul:1.15.4 
```


> 注意这里的版本号需要手动指定，consul没有默认的latest版本省略会报错, 这里使用的是1.15.4版本

> 这里我们直接启动了一个consul的server mode, 
> 也可以启动多个server来组成一个集群, 但是这里就不展开了. 
> 关于consul的相关内容:
> https://github.com/heda491001/consul-note

> 原本 udemy 课程上的演示还配置了ACL, 我怎么弄都没弄成功, 这次省略了

启动之后可以使用下边的命令查看consul的状态

```
$ docker exec consul-demo consul members
Node          Address         Status  Type    Build   Protocol  DC   Partition  Segment
0a0cf357a6f6  127.0.0.1:8301  alive   server  1.15.4  2         dc1  default    <all>
```

consul还提供了一个web的ui, 就是上边启动的8500端口, 可以直接在浏览器中打开查看

![consul-ui](image/sec7-consul-ui.png)

回到terraform, 在provider的tf文件的backend中配置为consul, 具体的内容如下
```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"

  backend "consul" {
    address = "localhost:8500"
    scheme  = "http"
    path    = "test/terraform.tfstate"
  }
}
```
核心的就是backend的配置, 其他的内容和之前的s3的配置是一样的  
> ``address = "localhost:8500"``  
> 这个是consul的地址, 和上边启动时候用的是一样的

> ``scheme  = "http"``  
也就是使用什么协议和consul通信, 这里使用的是http
(也支持https, 按理说https肯定是更推荐的, 但是这里就不展开了)

> ``path = "test/terraform.tfstate"``  
这个是保存state的路径, 也就是key的名字,   
这里使用的是test/terraform.tfstate

可以在consul上看到这个key的内容, 也即是state  
具体保存的内容其实之前保存在s3上是一样的

可以直接通过consul的ui来查看key-value的内容
![consul-state](image/sec7-consul-key-value.png)

也可以通过consul的命令来查看  
※ 这里是在docker的容器中执行的命令, 所以需要加上docker exec consul-demo

```
$ docker exec consul-demo consul kv get test/terraform.tfstate
```

# Re-creation Resources


有些时候, 有些直接apply无法更新  
会需要重新创建某些资源, 比如  
一个EC2实例
- 之前的实例被删除了, 是无法更新的
- 需要更新user data(启动后bootstrap), 但是这个客观上是没法之后更新的

可以使用``--replace``参数来重新创建资源  
具体的用法如下, replace后边的内容是resource的id
```
terraform apply -replace="aws_instance.example[0]"
```

> ※ 注意: 
> ``replace``不能和``-destroy``一起使用, 会报错

> 课程里提到是使用``taint``来标记, 但是这个命令已经被废弃了
> - ``taint``的用法是 ``terraform taint aws_instance.example[0]``, 标记被污染的资> 源  
> - 如果想要取消标记, 可以使用``terraform untaint aws_instance.example[0]``  
> - 这时候再使用``terraform apply``就会重新创建这个资源, ``apply``后会自动的取消标记  

## 补充: destroy mode 和 Refresh-only mode

在执行``apply``和``plan``的时候, 有3种模式

### normal mode
- 默认的模式, 也是之前使用的模式
- 会对比当前的state和tf配置文件的内容, 生成一个plan, 然后执行变更

### refresh-only mode
- 只会对比当前的state和tf配置文件的内容, 生成一个plan不会执行变更, 只更新state
- 使用场景:
  - 当state文件被意外的修改了, 比如手动修改了state文件
  - 手动修改了infra的配置, 需要调整state和tf配置文件的内容  
- 使用方法
  - ``terraform apply -refresh-only`` 或者 ``terraform plan -refresh-only``
  - 曾经可以只用``terraform refresh``来执行, 但是这个命令已经不推荐了
    - 因为使用``-refresh-only``执行时候, 可以会像normal mode一样提示变更的内容, 
    - 而``refresh``则会无提示地直接的更新state, 比较危险

> ※
其实也体现出了terraform的局限性, 可能也是因为是第三方的,  
他不能监视实际的infra的状态, 以此来更新state或者生成变更plan.  
而这个在一些第一方的IaC工具中是可以做到的, 比如:  
AWS的cloudformation就有漂移检测(drift detection)的功能.  
https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html

### destroy mode
- 会直接的删除所有的resource
- 使用场景:
  - 开发环境一次性的infra, 用完像清理干净
- 使用方法
  - ``terraform apply -destroy`` 或者 ``terraform plan -destroy``
  - 也可以直接使用``terraform destroy``来执行, 但现在已经不推荐了


# import

有时候, 会有一些已经存在的infra, 需要将其纳入terraform的管理
这时候就需要使用``import``命令

> ※ 注意:
> import只是将资源纳入terraform的管理, 并不会自动的生成tf配置文件  
> 需要手动的编写tf配置文件, 并且声明好向对应的resource

使用方法:
```
terraform import <resource_type>.<resource_name> <resource_id>
```

比如, 在aws上有一个vpc, id是vpc-xxxxxx
然后在tf配置文件中, 有一个aws_vpc的resource, 名字是vpc-1
配置大概如下
```
resource "aws_vpc" "vpc-1" {

  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags                 = {
    Name = "terraform-vpc"
  }
}
```
※ 当然实际操作时, 别忘了还有provider等其他的配置

这时候, 就可以使用import命令将这个vpc纳入terraform的管理
```
terraform import aws_vpc.vpc-1 vpc-xxxxxx
```

这里的``aws_vpc.vpc-1``就是resource的id, ``vpc-xxxxxx``就是vpc的id  
resource的id是由resource的type和name组成的, 用``.``来连接  

使用count的resource的id的话, id的格式是 ``<resource_type>.<resource_name>[<index>]``  
使用for_each的resource的id的话, id的格式是 ``<resource_type>.<resource_name>[<key>]``  
※ 注意 for_each的key是文字列, 所以在实际的使用中, 会加上双引号

> 备注:
> 在我们import的时候, 注意不要同一个resource给import多次
> 一个resource只能有一个id, 否则会报错
> 比如, 我已经用tf文件创建了一个vpc, 然后直接import到刚才的tf文件设定中的resource id上, 就会像下边这样报错
> ```
> aws_vpc.vpc: Importing from ID "vpc-0527a06f68db5ef9c"...
> aws_vpc.vpc: Import prepared!
>   Prepared aws_vpc for import
> ╷
> │ Error: Resource already managed by Terraform
> │
> │ Terraform is already managing a remote object for aws_vpc.vpc. To > import to this address you must first remove the existing object from > the state.
> ╵
> ```




