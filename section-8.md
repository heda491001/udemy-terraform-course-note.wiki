
# Overview of data source

Data sources allow Terraform to use information defined outside of Terraform,  
defined by another separate Terraform configuration, or modified by functions.

- Resources are data sources
- Providers have data sources
- Alternative data sources

other data sources
- Template
- HTTP
- External
- Consul


# HTTP data source

Basically , it's a way to get data from a http/https url to import into terraform template .  
the data's useage is similar to the ```data``` block in the resource section.

from the official doc's example ↓  
https://registry.terraform.io/providers/hashicorp/http/latest/docs/data-sources/http

```
data "http" "example" {
  url = "https://checkpoint-api.hashicorp.com/v1/check/terraform"

  # Optional request headers
  request_headers = {
    Accept = "application/json"
  }
}
resource "aws_vpc" "vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags = {
    Name = jsondecode(data.http.example.response_body)["product"]
  }
}
```

> NOTE:  
> To use the Https data source, first you need to add Http provider to your provider section.  
> ※ And don't forget to run ```terraform init``` to download the provider.   
> For above example, you need to add the following code to your provider section.
> ```
> terraform {
>   required_providers {
>     http = {
>       source = "hashicorp/http"
>       version = "3.4.0"
>     }
>   }
> }
> 
> provider "http" {
>   # Configuration options
> }
> ```
> which you can find in the official doc's example ↓
> ![](image/sec8-image1.png)

> NOTE:  
> http-provider has lots of other options and fields you can refer   
> https://registry.terraform.io/providers/hashicorp/http/latest/docs/data-sources/http#schema  
> the most important one is the ```response_headers``` and ```response_body```, in the example above,  
> we use the ```response_body``` to get the product name of the terraform.  
>
> 
> the ```response_headers``` is a string , but in json format,  
> so we need to use function ```jsondecode``` to decode it.  
> then it can be used as a map/object, like in the example above,   
> we use ```jsondecode(data.http.example.response_body)["product"]```  
> to get the value of the key ```product```

# Provider data source

Provider also has data source , which can be used to get some information from the provider.

like some meta information of the provider , or some information of the resource.

for example , the aws provider has data sources like below ↓
- ```aws_region``` :  
https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region  
which can be used to get the current region of the aws account.
- ```aws_availability_zones``` :  
https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones  
the AZs of the current region, which maybe can be used in the config of the ec2 resource.
- ```aws_ami``` :  
https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami  
provide the ami id of the specified ami name.


**example ↓**
```
# provider setting has been omitted
# Declare the data source
# https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones
data "aws_availability_zones" "available" {
  state = "available"
}

output "availability_zones" {
  value = data.aws_availability_zones.available.names
}

# https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

output "ami" {
  value = data.aws_ami.ubuntu.id
}
```


# Remote state data source

Remote state data source can be used to get the information from the **remote backend's**  terraform state file.  

> for example , our project has 2 modules , we applied the module-1 first .   
and and now we want to get the output of the module-1 to apply module-2.

> ATTENTION:  
> from the official doc ↓  
> ```The terraform_remote_state data source uses the latest state snapshot from a specified state backend to retrieve the root module output values from some other Terraform configuration.```
> key words here
> - **latest** state snapshot 
> - from a specified state **backend** :   
>   need to config a backend for data source side
> - **root** module :   
>   if u wish to make a nested module , u need to use the ```root``` module to get the output of the nested module.  
>   link: https://developer.hashicorp.com/terraform/language/state/remote-state-data#root-outputs-only
> - **output** values :  
>   only the data in output section can be used in the remote state data source. 
>   but : Although terraform_remote_state doesn't expose any other state snapshot information for use in configuration, the state snapshot data is a single object and so any user or server which has enough access to read the root module output values will also always have access to the full state snapshot data by direct network requests. Don't use terraform_remote_state if any of the resources in your configuration work with data that you consider sensitive.

**official doc ↓**
https://developer.hashicorp.com/terraform/language/state/remote-state-data



**example ↓**  

remote-status.tf
```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }
}

data "terraform_remote_state" "vpc" {
  backend = "consul"
  config = {
    address = "localhost:8500"
    scheme  = "http"
    path    = "test/terraform.tfstate"
  }
}

output "data-from-remote-state" {
  value = data.terraform_remote_state.vpc.outputs.vpc-id
}
```

In the output part of above example, the useage of the remote state data source is like below ↓
```
data
  .<type:terraform_remote_state>
  .<data_name: vpc>
  .outputs                          # since only outputs is available , here should always be "outputs"
  .<output_data_name: vpc-id>       # use the output name to get the value , 
                                    # do not need to add a ".value" after that
```


# Consul data source

The ``consul_keys`` resource reads values from the Consul key/value store.   
This is a powerful way dynamically set values in templates.

official doc ↓  
https://registry.terraform.io/providers/hashicorp/consul/latest/docs/data-sources/keys

**example ↓**

consul-data-source.tf
```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }
}

data "consul_keys" "data_source_name" {
  key {
    name = "key_name"
    path = "test/terraform.tfstate"
    default = "No value found"
  }
}

output "consul_keys" {
  value = jsondecode(data.consul_keys.data_source_name.var.key_name)["resources"]["1"]["name"]
}
```

> NOTE:
> we are using the previous example's consul backend to get the data from the consul server.
> the data format is json , so we need to use ```jsondecode``` to decode it.


# Template data source

**official doc ↓**  
https://registry.terraform.io/providers/hashicorp/template/latest/docs/data-sources/file

The template_file data source renders a template from a template string, which is usually loaded from an external file.

to use this data source , you need to add the following code to your provider section.  

below is a example ↓

```
terraform {
  required_providers {
    template = {
      source  = "hashicorp/template"
      version = "~> 2.2.0"
    }
  }
}


data "template_file" "example" {
  template = file("${path.module}/data/data.json")
  vars = {
    testdata = "This is a test of the template_file data source"
  }
}

output "example" {
  value = jsondecode("${data.template_file.example.rendered}")["test-data"]
}
```
the json file is like below ↓
```
{
  "testdata": "${testdata}"
}
```

Output ↓
```
$ terraform apply -auto-approve

... ...

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

Outputs:

example = "This is a test of the template_file data source"
```

> NOTE:
> template_file data source is literally a template ,  
> the ```vars``` in data source config part , will be replace the variable in the template file.

# Cloud-Init

Cloud-init is the industry standard multi-distribution method for cross-platform cloud instance initialization.

official doc ↓  
https://cloudinit.readthedocs.io/en/latest/

a example from the udemy course ↓  
https://github.com/xiaopeng163/learn-terraform-from-scratch/tree/master/code/cloud-init

What is cloud-init ?  
※ This sub-section is not a terraform topic ,  
can be considered as extension knowledge of template data source.
- Cloud-init is a tool to initialize the cloud instance (which is a VM , for example AWS ec2 instance )
  - When initial the VM , usually we provide some script (like bash script)
  - but not same script may not works on all OS (or can't if you consider windows & linux )
  - So here comes the cloud-init , which a tool (or a industry standard format) to initialize the VM
- cloud-init template is a yaml format file

back to the terraform , we can use the template data source 
to render the cloud-init mplate file , like below ↓
```
... ...
resource "aws_instance" "node" {
  instance_type          = var.instance_type
  ami                    = data.aws_ami.ubuntu.id
  subnet_id              = module.vpc.public_subnets[0]
  ... ...

  user_data = data.template_file.cloud-init.rendered
}

data "template_file" "cloud_init" {
  template = file("${path.module}/cloud-init/cloud-init.yaml")
  vars = {
    testdata = "this is a test"
  }
}
... ...
```









