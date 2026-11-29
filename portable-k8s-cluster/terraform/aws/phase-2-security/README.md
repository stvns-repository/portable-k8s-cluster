# Phase 2 - Security

> This second phase will create the underlying security controls of our EKS cluster.

Make sure that your terminal is in the correct directory: `/portable-k8s-cluster/terraform/aws/phase-2-security/`

- **Pre-requisites**
    **As a reminder, if you initially used a different region, make sure to change it on both items 1 and 2.**

  - **1.**: Create a new file named `backend.hcl` with the following details:
    ```hcl
    bucket = "<YOUR_S3_STATE_BUCKET_NAME>"
    region = "us-west-2"
    ```
  - **2.**: Create a new file named `terraform.tfvars` with the following details (used by `data.terraform_remote_state.phase1` to read Phase 1 state outputs):
    ```hcl
    bucket_name = "<YOUR_S3_STATE_BUCKET_NAME>"
    ```
  - **3.**: After which, initialize and apply Terraform:
    ```bash
    terraform init -backend-config=backend.hcl
    terraform plan
    terraform apply
    ```