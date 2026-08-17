# azure-network-security-devsecops
AWS Network Security Project with Terraform and DevSecOps Pipeline

This project implements a Hub-and-Spoke AWS network architecture using Terraform with:

Centralized security hub VPC
Multiple spoke VPCs (Dev, Test, Prod)
AWS Network Firewall
Security Groups (AWS equivalent of NSGs)
VPC Endpoints (Private Endpoints)
Transit Gateway (Hub-and-Spoke connectivity)
GitHub Actions DevSecOps pipeline
Security scanning
Policy-as-Code
Infrastructure validation
Automated deployments



Solution Architecture

                    +----------------------+
                    |     GitHub Repo      |
                    +----------+-----------+
                               |
                 GitHub Actions DevSecOps
                               |
     ---------------------------------------------------
     |            |               |                    |
Terraform   Checkov Scan    tfsec Scan         OPA Policies
Validate       |                |                    |
     ---------------------------------------------------
                               |
                         Terraform Apply
                               |
                  +------------+-------------+
                  |
          AWS Transit Gateway
                  |
     ------------------------------------
     |               |                 |
+---------+    +---------+      +---------+
| Dev VPC |    | Test VPC|      |Prod VPC |
+----+----+    +----+----+      +----+----+
     |              |                 |
     ----------------------------------
                  |
             Hub VPC
                  |
      +----------------------+
      | AWS Network Firewall |
      +----------------------+
                  |
      +----------------------+
      | Inspection Subnets   |
      +----------------------+
                  |
      +----------------------+
      | VPC Endpoints        |
      | S3, ECR, SSM, KMS    |
      +----------------------+

Project Structure

aws-network-security/
│
├── environments/
│   ├── dev/
│   ├── test/
│   └── prod/
│
├── modules/
│   ├── hub-vpc/
│   ├── spoke-vpc/
│   ├── transit-gateway/
│   ├── network-firewall/
│   ├── endpoints/
│   └── security-groups/
│
├── policies/
│   ├── terraform.rego
│   └── security.rego
│
├── .github/
│   └── workflows/
│       └── terraform.yml
│
├── main.tf
├── variables.tf
├── outputs.tf
└── versions.tf
