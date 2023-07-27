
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
> To use the Https data source, you need to add Http provider to your provider section.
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
> ![](/image/sec8-image1.png)

