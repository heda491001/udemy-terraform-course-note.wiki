
# Troubleshooting

first :
- Validating Configurations
- Enable verbose logging
- Resource taints
- Crash logs

## 4 Types of errors:

### Command Errors

- just using the wrong command or var
- e.g. 
  ```
  $ terraform plan -auto
  ╷
  │ Error: Failed to parse command-line flags
  │
  │ flag provided but not defined: -auto
  ```
- will be shown in the terminal when you run the command
- check the error message , `--help` and `--debug` options can help

### Syntax validation
- general syntax errors of tf code
  - e.g. missing a comma or a bracket
  ```

  ```
- can be found by running `terraform validate` or `terraform plan`
- run `terraform validate` first to check the syntax

### Provider validation
- provider specific errors
  - e.g. wrong variable name of the provider's resource
  - like 
  - ```

- can be find by running `terraform init` or `terraform plan`
- check the provider version, and docs

### Deployment errors
- only show up when you run `terraform apply`
  - e.g. : AWS s3 bucket name already exists (which should be unique globally)


# Verbose Logging

doc :  
https://developer.hashicorp.com/terraform/internals/debugging

we can config below 2 env variables for logging 
- `TF_LOG` 
  - for logging level
  - can be set to :
    - `TRACE` : most verbose
    - `DEBUG`
    - `INFO`
    - `WARN`  : default
    - `ERROR`
- `TF_LOG_PATH` 
  - for logging output file path

# Crash Logs

if us see crash logs like below,  
raise an issue on  terraform github repo with the crash log

![](image/section-12-crash-log.png)




