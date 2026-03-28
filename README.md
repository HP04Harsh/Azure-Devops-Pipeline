Azure Infrastructure Deployment via Azure DevOps
================================================
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/5c4a61d3-9e47-4777-b0f7-d2dfeb1d0bb7" />

This repository contains **Terraform** configurations to automate the provisioning of Azure resources through an **Azure DevOps CI/CD Pipeline**. It follows a modular structure to ensure maintainability and security by using remote state management.

📂 Project Structure
--------------------

**File Description**

main.tf - Defines the core Azure resources (e.g., Resource Groups, VNETs, VMs).

variable.tf - Declares the input variables used across the configuration.

terraform.tfvars- Contains the actual values for the defined variables (sensitive data).

provider.tf - Configures the Terraform providers (AzureRM) and required versions.

backend.tf - Configures the remote state storage in an Azure Storage Container.

azure-pipelines.yml - The CI/CD pipeline definition for Azure DevOps to automate Plan and Apply.

🛠️ Prerequisites
-----------------

Before you begin, ensure you have the following:

1.  **Azure Subscription**: To deploy the resources.
    
2.  **Azure DevOps Organization**: With a project created.
    
3.  **Storage Account**: An existing Azure Storage Account and Container to hold the terraform.tfstate file (as defined in backend.tf).
    
4.  **Service Connection**: An Azure Resource Manager service connection in Azure DevOps with "Contributor" or "Owner" permissions.
    

🚀 Setup & Installation
-----------------------

### 1\. Local Development (Optional)

If you want to run this locally for testing:

*   **Install Terraform**: [Download here](https://www.terraform.io/downloads).
    
*   **Login to Azure**: Run az login.
    
*   **Initialize**: Run terraform init.
    
*   **Plan**: Run terraform plan to see the changes.
    
*   **Apply**: Run terraform apply to deploy.
    

### 2\. Azure DevOps Pipeline Setup

1.  **Import Code**: Push this repository to your **Azure Repos**.
    
2.  **Create Pipeline**:
    
    *   Navigate to **Pipelines** > **New Pipeline**.
        
    *   Select **Azure Repos Git** and choose this repository.
        
    *   Select **Existing Azure Pipelines YAML file** and point it to /azure-pipelines.yml.
        
3.  **Variables**: Ensure your pipeline has access to the **Service Connection** name used in the YAML file.
    
4.  **Run**: Save and run the pipeline.
    

🛡️ Security Note
-----------------

*   **Never commit sensitive secrets**: Ensure terraform.tfvars does not contain plain-text passwords. Use **Azure Key Vault** or **Azure DevOps Secret Variables** for sensitive data.
    
*   **State Locking**: Using backend.tf ensures that multiple users cannot run Terraform simultaneously, preventing state corruption.
    

🤝 Contributing
---------------

Feel free to fork this repository and submit pull requests for any architectural improvements!
