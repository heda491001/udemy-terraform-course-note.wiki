
# Terraform Cloud Overview

## intro

After the state section and collobration section, you may have a concern that   
although Terraform is a great tool for IaC , but in real production environment,   
it's still take a lot of effort to manage the state file and collobration.  

> ※ Kind of like k8s , it's a great tool to use for container orchestration,   
> but for infra team, it's still take a lot of effort to manage the cluster.(like maintain the k8s control plane, HA , etc)

So to solve this problem, HashiCorp provide a SaaS service :  
Terraform Cloud. 

## What is Terraform Cloud

Terraform Cloud is a SaaS service provided by HashiCorp.

![](image/section11-terraform-cloud-overview.jpg)

Terraform Cloud can :
- store state file
- execute terraform plan/apply remotely  
- provide a web UI easy to use

Terraform Cloud didn't provide :
- terraform code repository  
  - Still need to store the terraform code somewhere else, like Github
  - but it can integrate with Github, or other VCS service

## key words

- Organization : 
  - A group of users, workspaces, and other resources within Terraform Cloud.
- Workspace : 
  - A group of infra , managed as a single unit.
  - like a project in Github
  - has 3 types : 
    - VCS-backed
    - API-driven
    - Terraform CLI-driven

# Terraform Cloud - CLI-driven Workspace

※ we will skip the part of `create a CLI-driven workspace`,  
quite simple, just follow the steps in the web UI.


1. you still need to install terraform in your local machine
2. login to terraform cloud  
   1. RUN  `terraform login`    
      it will open the browser and to the terraform cloud token creation page   
      (if you are not login yet , it will ask you to login first)
   2. create a token and copy it , paste the token to the terminal  
      ※ it will store the token in `~/.terraform.d/credentials.tfrc.json`
3. add below code to the `terrafrom` block in your code
   ```hcl
   cloud {
     organization = "your-organization-name"

     workspaces {
       name = "your-workspace-name"
     }
   }
   ```
4. now , you can run `terraform init` , `terraform plan` , `terraform apply` , etc.  
   it will run the terraform command in the terraform cloud.  
   ※ you can check the log in the terraform cloud web UI



> but since it's run the terraform command in the terraform cloud,  
> it will need to setup the credential to access the cloud provider.
> ※ like AWS, we used to setup the env vars in the local machine.
>
> so what we need to do is to setup the credential in the terraform cloud also.  
> 1. setup the env vars in the terraform cloud.  
>     there are 2 types of vars : terraform vars and env vars.   
>     compare to the local machine, it's like below :   
>     ・terraform vars = terraform.tfvars setup   
>     ・env vars = local machine env vars setup
> 
>     ![](image/section-11-aws-credential-var-setup.png)
>     
> 2. add the var setup in the terraform code.  
>    ```hcl
>     provider "aws" {
>       region = "us-east-1"
>       access_key = var.aws_access_key
>       secret_key = var.aws_secret_key
>     }
>
>     variable "aws_access_key" {
>       type = string        
>       sensitive = true 
>     }
>
>     variable "aws_secret_key" {
>       type = string        
>       sensitive = true 
>     }
>    ```

after run `terraform apply` , you can check the log in the terraform cloud web UI. in the `runs` tab.

![](image/section-11-terraform-cloud-run-log.png)

also, you can check the state file in the `state` tab.
![](image/section-11-terraform-cloud-state.png)

# Terraform Cloud - API-driven Workspace

※ we will skip the demo of section
basicly , it's just like the CLI-driven workspace,  
but instead of using the terraform command to run the terraform code,  
it's using the API to trigger the `terraform plan/apply`


# Terraform Cloud - VCS-backed Workspace

※ this might be the most common way to use the terraform cloud.

it's like :
- create a repo in the Github(or other VCS), and push the code to the repo.   
- create a workspace in the terraform cloud, and connect to the Github repo.
- execute the plan/apply in the terraform cloud web UI.
![](image/section-11-terraform-cloud-vcs-backed-workspace.png)

> just like the CLI-driven workspace,  
> we still need to setup the credential to access the cloud provider. 


> Note :
> if you want to use the VCS-backed workspace,   
> it will have some auto-trigger feature, by default.  
> like :  
> - commit to the master branch will trigger the plan/apply  
>   ※　luckily, it will require the confirmation before apply.
> - create a PR will trigger the plan (only)
> - merge a PR will trigger the apply  
>   ※ this will be auto-approved, so be careful.


# Clean up

for cli-driven workspace, we can clean up the resource by terraform command just as usual.

but more simple way is to delete the workspace in the terraform cloud web UI. 

- click the `Settings` tab
- click the `Destruction and Deletion` tab
- click the `Queue destroy plan` button
  - it will create a destroy plan to clean up the resource
- click the `Destroy workspace` button
  - will delete the workspace on the terraform cloud
