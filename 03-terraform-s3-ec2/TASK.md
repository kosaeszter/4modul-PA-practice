Task: Create AWS Resources with Terraform

Use Terraform to create AWS infrastructure.

Requirements
Create an S3 bucket.
Give it a unique name (e.g., my-terraform-test-bucket-1234).

Create an EC2 instance (Ubuntu).
Use an appropriate instance type (e.g., t2.micro).

Use Terraform HCL files (.tf) to define these resources.
Make sure your Terraform workflow includes:

terraform init → initialize the project
terraform plan → review the plan
terraform apply → create the resources
terraform destroy → delete the resources

Expected result

After applying Terraform, you should have:

A new S3 bucket in your AWS account.
A running EC2 instance.
You should be able to verify the resources in the AWS console.