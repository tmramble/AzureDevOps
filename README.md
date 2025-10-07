# AzureDevOps
Cloud Security Terraform Practice


# Cloud Security Terraform & Azure DevOps Practice

**Author:** Taylor Ramble  

---

## **Objective**
Demonstrate end-to-end **Infrastructure-as-Code (IaC)** and cloud security workflows using **Terraform** and **Azure DevOps**, applying **Agile principles** to organize, track, and execute work.  

---

## **1. Creating Azure DevOps Organization & Project**
- Created Azure DevOps **organization**: `RedactedForPrivacy`  
- Created **new project** for cloud security practice: `CloudSecurityPractice`
  
  <img width="680" height="229" alt="01" src="https://github.com/user-attachments/assets/7daf4029-bdde-4e37-b664-695532f4b237" />
  
-Set up **repository** for Terraform code and project files  
- Configured **version control with Git**  

---

## **2. Setting Up Agile Work Tracking**
- Structured work using **Agile framework** in Azure DevOps Boards:
  
<img width="550" height="309" alt="02" src="https://github.com/user-attachments/assets/a6c4e8ea-ed5e-4b23-9fa2-19d3d7e99215" />


| Level           | Title                                      | Description |
|-----------------|--------------------------------------------|-------------|
| **Epic**        | Implement Cloud Security Infrastructure with Terraform | High-level strategic goal for practicing secure IaC deployment. |
| **Feature/Issue** | Configure Terraform CI/CD Workflow in Azure DevOps | Medium-level deliverable to simulate pipeline workflow. |
| **Issue**       | Hosted Pipeline Parallelism Limitation     | Encountered error: <br>``##[error]No hosted parallelism has been purchased or granted.``<br>Workaround: Run Terraform commands locally to simulate CI/CD pipeline execution. |
| **Tasks**       | 1. Create Terraform configuration file (`main.tf`)<br>2. Initialize Terraform (`terraform init`)<br>3. Run `plan` & `apply` locally<br>4. Commit and push Terraform files<br>5. Document pipeline limitation and workaround | Small, actionable items to complete Feature/Issue. |

- Logged **all issues and blockers** in Azure DevOps Boards to demonstrate Agile tracking  

---

## **3. Running Terraform Workflow**

<img width="449" height="271" alt="1" src="https://github.com/user-attachments/assets/1875cc1a-f0bc-4bf8-bbee-6da72ccb55c7" />

- Opened **Cloud Shell** to run Terraform locally  
- Created **Terraform configuration file (`main.tf`)**
  
<img width="445" height="217" alt="2" src="https://github.com/user-attachments/assets/b5cceeb0-1e1d-4709-ab88-15cc604aac3c" />

```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "terraform-demo-rg"
  location = "East US"
}
````

* Initialized Terraform and verified provider:

```bash
terraform init
terraform plan
terraform apply
```

* Encountered **pipeline parallelism limitation**, resolved by **running Terraform commands locally**

---

## **4. Git & Repository Integration**

* Staged, committed, and pushed Terraform file to Azure DevOps repository:
  
<img width="459" height="397" alt="5" src="https://github.com/user-attachments/assets/c79e679a-4c29-4825-8eaa-365da34a2bfb" />

```bash
git add main.tf
git commit -m "Add Terraform demo resource group"
git push origin main
```

* Maintained version control and demonstrated **end-to-end workflow**

---

## **5. Dashboard Creation**

<img width="632" height="393" alt="6" src="https://github.com/user-attachments/assets/bba9996c-8ce8-4f3d-bc79-b0bef9ef327c" />

* Built a **AzureDevOps Board** for visualization:

  * Azure Resource Group deployment status
  * Terraform application metrics
  * Project progress tracking

* Dashboard provides **operational visibility** for IaC deployments

---

## **6. Wiki Documentation**


<img width="484" height="350" alt="7" src="https://github.com/user-attachments/assets/eb917efc-053e-4de9-b740-1ecb1f8eefb5" />

* Created project **wiki** to summarize:

  * Azure DevOps organization and project creation
  * Agile Epics, Features, Issues, and Tasks
  * Terraform workflow and command usage
  * Pipeline parallelism issue and workaround
  * Grafana dashboard screenshots and insights

* Wiki serves as **knowledge repository** for future reference and interview discussions

---

## **7. Key Learnings**

* Applied **Agile methodology** in project organization
* Learned to **handle blockers** (pipeline parallelism) using workarounds
* Practiced **Terraform workflows and IaC best practices**
* Reinforced **Git integration with Azure DevOps repository**
* Built **dashboards to monitor deployments and project progress**
* Documented all steps in a **wiki for reproducibility and clarity**

---

## **8. Next Steps**

* Expand Terraform configurations to deploy additional Azure resources (e.g., Storage Accounts, NSGs)
* Prepare **CI/CD pipeline YAML** for full automation once hosted parallelism is granted
* Enhance dashboards for deeper monitoring of cloud deployments
* Continue documenting Agile tasks and workflows for portfolio and interview use

```


