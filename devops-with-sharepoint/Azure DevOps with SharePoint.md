## Introduction

It is demonstrated CI / CD with Azure DevOps for a SharePoint client project.

## Features

* **YAML tasks** are used in the build pipeline to prepare a SPFx solution for deployment
* release pipeline executes **PnP PowerShell** and deploy to a SharePoint Online site
* **Azure Key Vault** to store the certificates used by the PnP PowerShell to connect to SharePoint (no username and password are needed and no secrets are stored in the solution)

The solution to be released is composed by:

* the SharePoint Framework (SPFx) solution [SPFx Tasks](https://github.com/leberns/spfx-tasks)
* the PnP provisioning site template [TasksPnPTemplate.xml](https://github.com/leberns/spfx-tasks/blob/main/template/TasksPnPTemplate.xml)
* the PowerShell script to execute the deployment [Deploy-TasksSolution.ps1](https://github.com/leberns/spfx-tasks/blob/main/scripts/Deploy-TasksSolution.ps1), i.e., install the SPFx solution and execute the PnP provisioning engine

## Prerequisites

* SharePoint Online tenant with a modern team site where to project is released (ex.: https://[YOUR-TENANT].sharepoint.com/sites/tasks-test)
* GitHub repository for the sources (https://github.com/)
* Azure tenant (login to https://portal.azure.com/)
* Azure DevOps organization ([Sign up, sign in to Azure DevOps](https://docs.microsoft.com/en-us/azure/devops/user-guide/sign-up-invite-teammates?view=azure-devops))
* Azure DevOps project (with Git as the version control)

### Installing PowerShell 7 (or later)

PnP PowerShell is multiplatform and therefore requires PowerShell 7, by the time of this writting.

Make sure you have PowerShell 7 (or a later version) on your system: [Installing various versions of PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell)

## Continuos integration

The build pipeline is created from the `Starter pipeline`.

Trigger: the build pipeline is triggered when a pull request is merged to the main branch.

The build pipeline uses YAML tasks to do the following:

1. prepare the SPFx solution for deployment
  1. install NodeJs
  2. install the package dependencies of the SPFx solution
  3. execute `gulp clean`
  4. execute `gulp build`
  5. execute `gulp bundle --ship`
  6. execute `gulp package-solution --ship`
2. copy the SPFx solution package, site template and deployment script
3. publish the files to the `drop` location

The following files are published to `drop`:
* [Deploy-TasksSolution.ps1](https://github.com/leberns/spfx-tasks/blob/main/scripts/Deploy-TasksSolution.ps1)
* [TasksPnPTemplate.xml](https://github.com/leberns/spfx-tasks/blob/main/template/TasksPnPTemplate.xml)
* `tasks.sppkg`

For details refer to the YAML file [azure-pipelines.yml](https://github.com/leberns/spfx-tasks/blob/main/azure-pipelines.yml)

## Continuos delivery

The PowerShell script `Deploy-TasksSolution.ps1` performs the deployment using PnP PowerShell. 

### PnP PowerShell preparation

The PowerShell script [Register-PnPApp.ps1](https://github.com/leberns/spfx-tasks/blob/main/scripts/Register-PnPApp.ps1) performs the initial registration of PnP PowerShell on a tenant.
Update the tenant name according to your tenant.

The steps below have to be done for the first time PnP PowerShell is used on a tenant.

1. execute `Register-PnPManagementShellAccess` to register the Azure AD Application `PnP Management Shell`

After consent is given the Azure AD Application will be avaiable unter `Enterprise applications` of your [Azure tenant](https://portal.azure.com/)

2. register a new Azure AD Application for PnP PowerShell, see the cmdlet `Register-PnPAzureADApp` in `Register-PnPApp.ps1` for this.

With `Register-PnPAzureADApp` a new Azure AD Application is created, the administrator has to give consent and the certificates to access the tenant are generated (so that username and password are not needed for PnP to connect to SharePoint).

The `$app` variable of the script `Register-PnPApp.ps1` has information about the application registration.

Make note of the client Id as available from `$app.'AzureAppId/ClientId'`.  The client Id is also the `PnPAzureDevOps` application Id available under `Enterprise applications` in Azure portal.

The private key of the certificate encoded as a base 64 string is stored in a local file: `certificates\PnPAzureDevOps-Base64Encoded.txt`.

Because of the `.gitignore` none of the certificate files are saved into the Git repository. The deployment script has to receive this information from the Azure Key Vault.

Further details about how to register PnP PowerShell under [Authentication](https://pnp.github.io/powershell/articles/authentication.html).

### Enabling the site collection app catalog

Enable app calatog at the site where the project is released.

This is optional, for this demonstration the SPFx solution was added to the app catalog of the site collection and to the not tenant one.

Update the PowerShell script with your details for that [Enable-AppCatalogSiteCollection.ps1](https://github.com/leberns/spfx-tasks/blob/main/scripts/Enable-AppCatalogSiteCollection.ps1)

### Azure Key Vault preparation

The certificate private key and client Id have to be stored in the Azure Key Vault.

The picture below shows them stored in the Key Vault after completing the steps below:

[[10-Key-vault-secrets.png|Secrets in key vault]]

Steps:

1. **Create a Key Vault** - under `https://portal.azure.com/` > `Key vaults`, create a key vault named `PnPAzureDevOpsVault`.

2. **Store the certificate private key as base 64** - under `Secrets` click on `Generate/Import` and name the secret `PnPAzureBase64Certificate`. Copy the content of the file (`certificates\PnPAzureDevOps-Base64Encoded.txt`) into the `Value` field and hit `Create`.

3. **Store the client Id** - under `Secrets` click on `Generate/Import` and name the secret `PnPAzureClientId`. Copy the client Id into the `Value` field and hit `Create`.

4. **Grant permissions to the key vault:**

The pipeline has to have access to the key vault, otherwise the tasks fail to get the secrets.

A security principal is created automatically during the pipeline configuration, for details refer to "Task 1: Creating a service principal" under [Using secrets from Azure Key Vault in a pipeline](https://azuredevopslabs.com/labs/vstsextend/azurekeyvault/).

Grant access to this security principal under `Access policies` > `Add Access Policy`

* Check under `Secret permissions`: `Get`, `List`.
* Under `Select principal`, select the principal. The principal name follows the pattern **[Your organization name]-[Azure DevOps project name]-[GUID]**, ex.: `LebernsAg-SPFxTasks-b57e1ec0-f360-4302-820d-5cf245939b5b`

The access policies given to the security principal:

[[20-Key-vault-access-policies.png|Acces policies]]

#### Troubleshooting permissions

If in doubt about the security principal name, continue the configuration and while running the release pipeline an error displaying the `oid` of the security principal is displayed. You can search for the `oid` under `Select principal` to find the right security principal.

Error example:

```
2021-08-10T19:38:40.3598787Z Downloading secret value for: PnPAzureBase64Certificate.

2021-08-10T19:38:41.5453179Z ##[error]
PnPAzureBase64Certificate: "The user, group or application 'appid=***;oid=d14cd98d-c2f1-4b71-83f1-05984314d135;iss=https://sts.windows.net/***/' does not have secrets get permission on key vault 'PnPAzureDevOpsVault;location=switzerlandnorth'. For help resolving this issue, please see https://go.microsoft.com/fwlink/?linkid=2125287. The specified Azure service connection needs to have Get, List secret management permissions on the selected key vault. To set these permissions, download the ProvisionKeyVaultPermissions.ps1 script from build/release logs and execute it, or set them from the Azure portal."

2021-08-10T19:38:41.5457474Z Uploading D:\a\r1\a\ProvisionKeyVaultPermissions.ps1 as attachment
```

### Project variables configuration

In your Azure DevOps project, `Pipelines` > `Library`, create a `Variable group` named `Release Variables`.

Create the variables:

* `baseSiteUrl = https://YOUR-TENANT.sharepoint.com/sites/tasks-`
* `dropPath =` _ + DevOps organization + project name, all in lower case, ex.: `_leberns.spfx-tasks`
* `pnpTemplateFileName = TasksPnPTemplate.xml`
* `spfxSolutionFileName = tasks.sppkg`
* `tenant = YOUR-TENANT.onmicrosoft.com`

After completing further configurations these variables are available during release to the [Deploy-TasksSolution.ps1](https://github.com/leberns/spfx-tasks/blob/main/scripts/Deploy-TasksSolution.ps1) script as **environment variables**.

Example of the variables:

[[30-Release-pipeline-library-variables.png|Release variables]]

### Release pipeline configuration

In your Azure DevOps project, `Pipelines` > `Releases`, click on `+ New` and select `New release pipeline`, choose `Empty job` to start.

After completing the configuratiin steps the release pipeline looks like this one:

[[40-Release-pipeline-overview.png|Overview of the release pipeline]]

Steps:

1. **Define the artifacts** -  for `Artifacts` use your build pipeline:

[[50-Release-pipeline-artifacts.png|Artifacts configuration]]

The source alias is like `_leberns.spfx-tasks` (as per the `dropPath` variable above).

2. **Rename the stage** - rename the stage to `Deploy to Test`

3. **Make the Release Variables available to the pipeline** - under `Variables` tab, `Variable groups` > click on `Link to variable group`:

[[60-Release-pipeline-link-variables.png|Linking variables]]

#### Release tasks

Under `Tasks` tab, `Deploy to Test` stage > add the Agent jobs (see the steps below for details):

* `Azure Key Vault` - this task makes key vault secrets available for the pipeline
* `PowerShell` - to execute the deployment script

[[65-Release-pipeline-tasks.png|Tasks overview]]

Steps:

1. **Azure Key Vault task configuration**

* `Display name: Read Key Vault PnPAzureDevOpsVault`
* `Azure subscription`: (select your subscription)
* `Key vault: PnPAzureDevOpsVault`
* `Secrets filter: PnPAzureBase64Certificate,PnPAzureClientId`

[[70-Release-pipeline-azure-key-vault-task.png|Azure Key Vault task configuration]]

2. **PowerShell task configuration**

* `Display name: Deployment PowerShell Script`
* select `File Path`
* `Script path: $(System.DefaultWorkingDirectory)/_leberns.spfx-tasks/drop/Deploy-TasksSolution.ps1` - update according to your dropPath
* `Arguments: -pnpAzureClientId $(PnPAzureClientId)`
* `ErrorActionPreference: Stop`
* `Environment Variables:`
  * `deployment = test`
  * `pnpBase64CertificateSecret = $(PnpBase64CertificateSecret)`

The client Id is passed as a **parameter** (`pnpAzureClientId`).

The private key of the certificate encoded as a base 64 string is passed as an **environment variable** (`pnpBase64CertificateSecret`).

The variable `deployment` is used by the script to define the URL of the site collection where to release.

[[80-Release-pipeline-powershell-and-secrets.png|PowerShell task and the secrets passed to it]]

## Executing the pipelines

* create a new branch in Git, do a change in the sources and create a pull request to main
* approve and merge the pull request
* the build pipeline should start
* wait until completed - check under your build pipeline > `Related` > `1 published` - should display the 3 files published to drop.
* go to `Releases` and click on `Create release`

[[90-Release-pipeline-execution.png|Release pipeline execution]]

## References

* [Authentication](https://pnp.github.io/powershell/articles/authentication.html)
* [Using secrets from Azure Key Vault in a pipeline](https://azuredevopslabs.com/labs/vstsextend/azurekeyvault/)
* [Installing various versions of PowerShell](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell)

Very good articles about SPFx and Azure DevOps:

* [How to: Use PnP.PowerShell to deploy SharePoint apps with Azure DevOps](https://coreyroth.com/2021/01/20/how-to-use-pnp-powershell-to-deploy-sharepoint-apps-with-azure-devops/)
* [How to: Setup CI / CD in Azure DevOps with the help of SPFx Generator](https://coreyroth.com/2019/05/06/how-to-setup-ci-cd-in-azure-devops-with-the-help-of-spfx-generator/)
* [CI/CD with SharePoint Framework (SPFx)](https://devblogs.microsoft.com/premier-developer/ci-cd-with-sharepoint-framework-spfx/)

Also interesting about using certificates with PnP PowerShell and Azure Cloud Shell:

* [Getting Started with Azure Shell and PnP PowerShell with Certificates](https://techcommunity.microsoft.com/t5/microsoft-365-pnp-blog/getting-started-with-azure-shell-and-pnp-powershell-with/ba-p/2315482)
