
# Terraform with GitHub Actions 

Though CI/CD is not a core part of Terraform,
in this section we will show a simple example of GitHub Actions integration with Terraform.

## GitHub Actions

GitHub Actions is a CI/CD tool that is built into GitHub.
we will skip the details of GitHub Actions , the template of the workflow is as follows:

```yaml
name: terraform plan and apply
on: [push]
jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2
      - name: terraform install
        run: |
          wget -O- https://apt.releases.hashicorp.com/gpg | gpg --dearmor | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg
          echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
          sudo apt -y update && sudo apt install -y terraform
          terraform version
      - name: terraform init
        run: |
          terraform init
      
      - name: terraform plan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          terraform plan
```

> Note:   
> This workflow:
> - is triggered on `push` to the repository
> - is running on `ubuntu-latest` image
> - has 4 steps:
>   - Checkout the repository
>   - Install Terraform
>   - Run `terraform init`
>   - Run `terraform plan`
>     - in the 4th step, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets  
>   are used to authenticate to AWS. which are defined in the repo settings in GitHub.
>
> this file is located in `.github/workflows/apply.yml` in the repository.


the terraform code is as follows:

```hcl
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
  region     = "eu-central-1"
}

resource "aws_vpc" "vpc" {
  cidr_block           = "10.1.0.0/16"
  enable_dns_hostnames = true
  tags = {
    Name = "my-vpc"
  }
}
```

> Note:  
> Basically, tf template has no difference with the previous code.   
> 
> But this is just a demo , we using the default state local backend  
> In actual production, we should use remote backend like S3 or Consul.  
> 
> Because if we use local state file , every time the Actions is triggered,   
> it will create a new instance and the state will be lost.  


