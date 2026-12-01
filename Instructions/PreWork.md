# Build AI Agents in Teams

The following prerequisites must be completed prior to attending the Dev Camp. Any missed steps may lead to delays or prevent you from completing the Dev Camp.

***High-Level Requirements:***

- ***M365 Tenant with custom app upload enabled***
- ***Azure subscription with credits to deploy an Azure OpenAI LLM model OR an LLM API key of your choice***
- ***Install Node.JS / NPM***
- ***Install Teams CLI***
- ***Install Azure CLI***
- ***Install VS Code***
- ***Install PowerShell***

## M365 Tenant with custom app upload enabled

**Create an M365 Developer Account** ([Developer Program | Microsoft 365 Dev Center](https://developer.microsoft.com/en-us/microsoft-365/dev-program))

- You will likely need to create a new personal Microsoft account or use your personal e-mail to sign up for this.

  * ![M365 Developers sign up page](./imgs/M365devsignup.png)

- Once your sandbox is up, you ***must enable custom app uploads.*** You can enable custom app uploads in Teams Admin Center ([Edit app setup policy - Microsoft Teams admin center](https://admin.teams.microsoft.com/policies/app-setup/edit/R2xvYmFs)).
  - Navigate to **Teams Apps → Setup Policies → Global (Org-wide)** and ensure "Upload Custom Apps" is enabled.

    * ![Custom app upload setting in Teams Admin Center](./imgs/customappupload.png)

- Custom app upload policies take 24–48 hours to permeate through Entra and Teams. If you fail to enable these now, you will likely face deployment issues at the Dev Camp.

## Azure subscription with credits to deploy an Azure OpenAI LLM model

- **Set up an Azure OpenAI Key**
  - Log in to Microsoft Foundry with the Microsoft account attached to your Azure subscription: [https://ai.azure.com/nextgen](https://ai.azure.com/nextgen)
  - Note that this account may be different from your M365 test tenant account; that's OK.
  - On the homepage, you will need the API key and the Azure OpenAI Endpoint:

     ![Microsoft Foundry API Key and URI location](./imgs/APIkeyandURI.png)

  - On the same page, you can click "Explore models" to find a model to deploy prior to your Dev Camp session.

     ![Microsoft Foundry explore models button location](./imgs/Exploremodels.png)

  - Ensure you can deploy any GPT model prior to the Dev Camp.
  - If you want to pre-deploy your model before the Dev Camp, take note of your deployment name, as you will need it for the Dev Camp.

     ![Microsoft Foundry deploymnet flow showing deployment name](./imgs/deploymnetName.png)

## Install Node.JS / NPM

- Install Node.JS/NPM here: [*Node.js — Download Node.js®*](https://nodejs.org/en/download). Click on *Windows Installer*:

   ![Node.JS Installation page](./imgs/NodeInstaller.png)

- Ensure Node and NPM are usable by testing:
  - Open Command Prompt
  - Run: `npm -version`
  - Run: `node -v`
  - Both should return a version number

## Install Teams CLI

- *Install Teams CLI*
  - *Open Command Prompt*
  - *Run:* `npm install -g @microsoft/teams.cli`
- *Test Teams CLI Install*
  - Run: `teams --version`
  - *Command should return a version number*

## Install Azure CLI

- Install Azure CLI
  - Follow the documentation guidance and install whichever version is appropriate for your machine: [Install the Azure CLI on Windows | Microsoft Learn](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest&pivots=msi)
- Test Azure CLI
  - Run: `az -v`
  - Command should return a version number

## Install VS Code

- Install VS Code
  - Follow the link to install the VS Code version appropriate for your machine: [Download Visual Studio Code - Free AI Code Editor for Mac, Linux, Windows](https://code.visualstudio.com/download)
- Test VS Code
  - Ensure you can open VS Code on your machine successfully.

## Install PowerShell

- Install PowerShell 7 for Windows
  - Follow the link to install PowerShell 7 via MSI installer package: [Download PowerShell 7 via MSI Installer Package](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.6#install-the-msi-package)
  - Ensure you can open PowerShell on your machine succesfully. 

**Resources to bring to the Dev Camp:**

- Azure OpenAI Key
- Azure OpenAI Endpoint
- Azure OpenAI Deployment Name
