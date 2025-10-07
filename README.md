# AzureDevOps
Cloud Security Terraform Practice


# Cloud Security Terraform & DevOps Practice

**Author:** Taylor Ramble

---

Objective

Demonstrate end-to-end Infrastructure-as-Code (IaC) and cloud security workflows using Terraform and Azure DevOps, while applying Agile project management practices for organization, tracking, and execution.

1. Agile Organization & Work Item Hierarchy

Followed Agile methodology to structure work in Azure DevOps Boards:

Level	Title	Description
Epic	Implement Cloud Security Infrastructure with Terraform	High-level goal for practicing secure IaC deployment in Azure.
Feature / Issue	Configure Terraform CI/CD Workflow in Azure DevOps	Breaks down Epic into actionable mid-level work items. Includes CI/CD pipeline setup and Terraform workflow.
Issue	Hosted Pipeline Parallelism Limitation	Encountered: ##[error]No hosted parallelism has been purchased or granted.
Workaround: Ran Terraform commands locally to simulate CI/CD pipeline execution.
Tasks	1. Create Terraform configuration file (main.tf)
2. Initialize Terraform (terraform init)
3. Run plan & apply locally
4. Commit and push Terraform files to Azure DevOps
5. Document pipeline limitation and workaround	Small, actionable items to complete the Feature/Issue.

This structure demonstrates Agile planning, prioritization, and transparent tracking of work items, including blockers like parallelism issues.

2. Terraform Workflow

Created main.tf for Azure provider and a demo Resource Group:

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "terraform-demo-rg"
  location = "East US"
}


Executed Terraform locally due to pipeline restrictions:

C:\Terraform\terraform.exe init
C:\Terraform\terraform.exe plan
C:\Terraform\terraform.exe apply

3. Git & Azure DevOps Integration

Staged, committed, and pushed changes:

git add main.tf
git commit -m "Add Terraform demo resource group"
git push origin main


Ensured version control and collaboration practices even without running the hosted pipeline.

4. Dashboard Creation

Built a Grafana dashboard to visualize:

Azure Resource Group deployment status

Terraform application metrics

Project progress and infrastructure monitoring

Helps track IaC deployments and demonstrates operational visibility.

5. Key Learnings

Applied Agile principles: structured work into Epics, Features, Issues, and Tasks.

Learned to handle blockers (e.g., hosted parallelism restriction) with workarounds.

Practiced Terraform + Azure cloud workflow locally.

Reinforced Git and Azure DevOps repo integration.

Built dashboards to monitor infrastructure and project progress.

6. Next Steps

Expand Terraform configurations to deploy additional Azure resources.

Prepare CI/CD pipeline YAML for full automation once hosted parallelism is granted.

Continue enhancing dashboards for monitoring deployments and metrics.

Use this project as a portfolio example for Agile cloud security and DevOps workflows.
