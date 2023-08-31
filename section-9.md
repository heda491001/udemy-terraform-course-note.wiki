
`Collaboration`

# Overview

This section will cover some topics which should to be considered ,  
when collaborate with other members in an actual terraform projects.

> including:  
> - share the state (remote state)
> - share the variables
>   - env variables
>   - secrets (sensitive data, like password)
> - multiple environments management
>   - mutiple env's state 
>   - mutiple env's variables

# multi-env multi-folder

※ image from the udemy course ↓  
https://learn-terraform-from-scratch.readthedocs.io/en/latest/_images/multi-env-folder.PNG

App  
　|  
　+-- dev --- terraform.tfvars  
　|  
　+-- test -- terraform.tfvars  
　|  
　+-- prod -- terraform.tfvars  
　|
　+-- main.tf
  +-- variables.tf

The main idea is :
- each env has its own folder , which includes: 
  - state file
  - variables file (terraform.tfvars)
- all envs share the same code (same .tf files template)

demo code:

`main.tf`
```
locals {
  common_tags = {
    Environment = "${var.environment}"
  }
}

# create vpc
resource "aws_vpc" "my_vpc" {
  cidr_block           = var.vpc_cidr_block
  instance_tenancy     = "default"
  enable_dns_hostnames = true
  tags                 = merge(local.common_tags, { Name = "my-vpc-${var.environment}" })
}

# Create a Subnet
resource "aws_subnet" "my_subnet" {
  count      = var.subnet_count
  vpc_id     = aws_vpc.my_vpc.id
  cidr_block = cidrsubnet(var.vpc_cidr_block, 8, count.index)
  tags       = merge(local.common_tags, { Name = "my-subnet-${var.environment}-${count.index}" })
}

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}
```

`variables.tf`
```
variable "vpc_cidr_block" {
  type        = string
  description = "base cidr block for vpc"

}
variable "subnet_count" {
  type        = number
  description = "number of subnets to create"
}

variable "environment" {
  type        = string
  description = "environment name"
}

variable "aws_region" {
  type    = string
}
```


`common.tfvars`
```
aws_region = "eu-central-1"
```

`dev/terraform.tfvars`
```
vpc_cidr_block = "10.0.0.0/16"
subnet_count = 1
environment = "dev"
```

`prod/terraform.tfvars`
```
vpc_cidr_block = "10.2.0.0/16"
subnet_count = 2
environment = "prod"
```

command:
```
$ terraform init

// Dev Environment
$ terraform apply -var-file=common.tfvars -var-file=dev/terraform.tfvars -state=dev/terraform.tfstate

...
aws_vpc.my_vpc: Creating...
aws_vpc.my_vpc: Still creating... [10s elapsed]
aws_vpc.my_vpc: Creation complete after 12s [id=vpc-0fe0907f23bcc4da3]
aws_subnet.my_subnet[0]: Creating...
aws_subnet.my_subnet[0]: Creation complete after 0s [id=subnet-087463bd102586fbd]


// test Environment
$ terraform apply -var-file=common.tfvars -var-file=test/terraform.tfvars -state=qa/terraform.tfstate

// Prod Environment
$ terraform apply -var-file=common.tfvars -var-file=prod/terraform.tfvars -state=prod/terraform.tfstate

... ...
aws_vpc.my_vpc: Creating...
aws_vpc.my_vpc: Still creating... [10s elapsed]
aws_vpc.my_vpc: Creation complete after 12s [id=vpc-06a48992e09ab634b]
aws_subnet.my_subnet[0]: Creating...
aws_subnet.my_subnet[1]: Creating...
aws_subnet.my_subnet[1]: Creation complete after 0s [id=subnet-079889678659af73a]
aws_subnet.my_subnet[0]: Creation complete after 0s [id=subnet-0100a7eb9678c8963]

```


# multi-env multi-workspace

> ※ multi-folder is not a very good idea,  
> because we need to provide the path of state file and variables file  
> every time we run terraform command. (which could be a bit annoying)  
>
> so here comes the workspace.

workspace is a feature of terraform,  
which allows us to manage multiple environments.

※ actually it works like workspace as a config of your local terraform client.

command of workspace:
```
// create a new workspace
$ terraform workspace new dev
$ terraform workspace new test
$ terraform workspace new prod

// list all workspaces 
$ terraform workspace list

// or show current workspace
$ terraform workspace show

// switch to another workspace
$ terraform workspace select dev

// delete a workspace
$ terraform workspace delete dev
```

If we don't specify the workspace,  
it will use the workspace "default" .

example of workspace: 

`main.tf`
```
locals {
  common_tags = {
    Environment = "${terraform.workspace}"
  }
}

# create vpc
resource "aws_vpc" "my_vpc" {
  cidr_block           = var.vpc_cidr_block[terraform.workspace]
  instance_tenancy     = "default"
  enable_dns_hostnames = true
  tags                 = merge(local.common_tags, { Name = "my-vpc-${terraform.workspace}" })
}

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }
  required_version = ">= 1.2.0"
}

```

`variables.tf`
```
variable "vpc_cidr_block" {
  type        = map(string)
  description = "base cidr block for vpc"
}
```

`terraform.tfvars`
```
vpc_cidr_block = {
  dev  = "10.0.0.0/16"
  test   = "10.1.0.0/16"
  prod = "10.2.0.0/16"
}
```

command:
```
$ terraform init

... ...

$ terraform workspace list
  default
  dev
* prod
  test

$ terraform workspace select dev
Switched to workspace "dev".

$ terraform apply -auto-approve

... ...
Plan: 2 to add, 0 to change, 0 to destroy.
aws_vpc.my_vpc: Creating...
aws_vpc.my_vpc: Still creating... [10s elapsed]
aws_vpc.my_vpc: Creation complete after 12s [id=vpc-00304ce9f084e7490]
aws_subnet.my_subnet[0]: Creating...
aws_subnet.my_subnet[0]: Creation complete after 0s [id=subnet-05dd450eb3f612bd7]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

```

> after executing the example above,  
> we can find the state file is stored in the folder "terraform.tfstate.d" ,  
> each workspace has its own state file.  
> 
> and in the folder ".terraform" , we can find a file named "environment" ,
> which is the config of current workspace we are using.
> ```
> $ ll
> total 8
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:22 ./
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:09 ../
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:15 .terraform/
> -rwxrwxrwx 1 hesai hesai 1407 Aug 30 01:15 .terraform.lock.hcl*
> -rwxrwxrwx 1 hesai hesai  859 Aug 30 01:09 main.tf*
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:11 terraform.tfstate.d/
> -rwxrwxrwx 1 hesai hesai  142 Aug 30 01:09 terraform.tfvars*
> -rwxrwxrwx 1 hesai hesai  210 Aug 30 01:09 variables.tf*
> 
> $ find terraform.tfstate.d/ 
> terraform.tfstate.d/
> terraform.tfstate.d/dev
> terraform.tfstate.d/dev/terraform.tfstate
> terraform.tfstate.d/prod
> terraform.tfstate.d/test
> 
> $ ll .terraform/
> total 0
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:15 ./
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:22 ../
> -rwxrwxrwx 1 hesai hesai    3 Aug 30 01:11 environment*
> drwxrwxrwx 1 hesai hesai 4096 Aug 30 01:15 providers/
> 
> $ cat .terraform/environment 
> dev
> 
> ```
>
> so if we use the workspace feature,  
> the state file and variables file will be separated by workspace automatically.  
> in above example, we didn't set up a backend, by default  
> it will use local state file and separated by folder for each workspace.
>
> As for backend like consul, it will be separated by key. like below:   
> Anyway, the state will be separated by workspace automatically.  
>
> ![](image/section-9-mutli-workspace-consul-state.png)
> 
























