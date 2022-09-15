# Welcome to the terraform-provider-netapp-cloudmanager wiki!

## Handling sensitive input variables in Terraform

Please see
* https://www.terraform.io/language/state/sensitive-data
* https://learn.hashicorp.com/tutorials/terraform/sensitive-variables

In a nutshell
1. declare sensitive variables in a variable.tf files, and reference them in other resources files
2. initialize the variables by using a `.tfvars` file or by environment variables of the form: `TF_VARS_<var_name>`

For instance, in variables.tf
```
variable "cvo_svm_admin_password" {
  type      = string
  sensitive = true                 // NOTE: requires Terraform 0.14 or above
}
```
access the variable in other .tf files as
```
svm_password = var.cvo_svm_admin_password
```

and then initialize the value with

either
```
export TF_VAR_cvo_svm_admin_password=my_password
```

or use a protected .tfvars file with
```
cvo_svm_admin_password = "my_password"
```