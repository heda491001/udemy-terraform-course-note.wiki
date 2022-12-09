

# 概要

本章主要也是一个实验, 使用terraform在AWS上deploy一个web server  

aws console使用的相关的就略过了, 不再详细的记录

实验的内容大概包括

- 如果没有, 创建一个vpc
- 创建一个ec2实例, 包括
    - vpc的选定
    - ssh的secret-key的设定
    - ami镜像的设定
    - storage的选定
    - sg的设定
- 再已创建的ec2上安装nginx服务  
直接使用apt安装就行, 具体的命令可以参考下边:   
    - 先更新以下apt的源  
        ```sudo apt-get update```
    - 安装nginx   
        ```sudo apt-get install nginx```
    - 安装完成时应该会自动启动服务, 查看一下nginx的状态  
        ```sudo service nginx status```
    - 最后, 使用curl命令get一下本地80端口   
        ```curl localhost```


# 关于 AWS cli 

在之前我们之前的例子中, provider的credentials我们会通过下边的方法进行设定

```
....

provider "aws" {
  access_key = var.aws_access_key
  secret_key = var.aws_secret_key
  region     = var.aws_regions[0]
}

....
```

但实际上, 如果在我们的系统上安装了aws cli,   
那么terraform在执行是会自动的读取使用aws cli的相关设定 ,   
这里tf文件内的整个 provider 部分都都可以省略


