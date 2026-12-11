## Overview

Most agentic interactions take place in a one-to-one chat. In this lab, you will create an agent that primarily works in collaborative spaces like group chats and channels in Microsoft Teams. Throughout this lab, you'll create an agent that achieves the following: 

- Read channel conversations and summarize threads.
- Pull live data from an external contract management system through MCP.
- Post shared Adaptive Cards that the whole channel can update.
- Send targeted messages to the person who took an action on an adaptive card.

We'll build this agent in a real Microsoft 365 Enterprise tenant with an Azure OpenAI key. You'll leave this lab with a fully functional collaborative agent you can resuse to help create your own Teams agent. This agent was built using the Teams SDK. Teams SDK is available in Typescript, .NET, and Python. 

## Lab Breakdown
This lab is divided into 6 exercises:

**Exercise 0: Build and run your first agent**
   - Setup your M365 Enterprise tenant to accept sideloaded apps
   - Setup your development environment
   - Configure the agent to use Azure OpenAI with Microsoft Foundry
   - Bootstrap your agent with Teams CLI
   - Run your agent in Teams

**Exercise 1: Enable Collaboration**
   - Create mock data in your M365 Enterprise tenant
   - Update RSC permissions for your agent
   - Add your agent to a channel & run your agent
   - Enable @mentions, thread reading, and summaries
   - Cleanup your envrionment

**Exercise 2: Connect Tools via MCP**
   - Connect the agent to an MCP server to interact with a Contract Management System.


**Exercise 3: Create Shared Checklists**
   - Enhance your agent to generate interactive Adaptive Cards in Microsoft Teams.

**Exercise 4: Send Targeted Notifications**
   - Notify users when checklist items are updated via private targeted messages

 **Exercise 5: Send HTML Widgets**
   - Expand on the use of adaptvie cards by exploring new HTML widgets and how they are implemented

---
<br>

# [Day 1] Exercise 0: Build & Run Your First Agent

In this exercise, you will: 
   1. Setup your M365 Enterprise tenant to accept sideloaded apps
   2. Setup your development environment and explore the agents code structure
   3. Configure the agent to use Azure OpenAI with Microsoft Foundry
   4. Bootstrap your agent with Teams CLI
   5. Run your agent in Teams

---

### Step 1: Enable Sideloading apps and agents for the Tenant

>Sideloading enables users in your organization to upload custom apps for use in resources. This is required for installing apps that are not listed in the store. 

1. Open PowerShell and install the Teams module with this command,
```PowerShell
Install-Module -Name MicrosoftTeams -Force -AllowClobber -Scope CurrentUser
```
2. Login with the test tenant resource you setup in the pre-work: 
```Powershell 
Connect-MicrosoftTeams
```
3. One logged in, check the status of sideloading in your tenant with the following command:
```Powershell 
Get-CsTeamsAppSetupPolicy -Identity Global | Select-Object AllowSideLoading
```
> If your response is `true` you can skip ahead to Step #2
4. If the response was false, you need to enable sideloading, refer to the [instructons in the pre-work](PreWork.md) to do so. You may not be able to finish this portion of the lab today, sideloading may take up to 24-48 hours to propogate through all systems.

5. Close the PowerShell window

---

### Step 2: Setup your development environment

> The `.env` file contains all of the variables your agent needs to connect to AI resources and to the Agent Communication Service (ACS) to facilitate conversations. These files are typically hidden to prevent leaking API keys and other secrets.

1. In this GitHub repo download the entire repo, save it to your PC, and extract it. You'll need to access this folder often, so try to keep it in a place where you can easily navigate to it via PowerShell. 
2. Open Visual Studio Code
3. In the top left corner click **File** then **Open Folder**
4. Find the folder you just extracted, it should be named  `BuildAIAgentsInTeams - main` 
5. In that folder, select `Zava Help Desk` and click **Select Folder**. This should open a new window of VSCode.
6. Examine the contents of each folder.
> You can close the old Visual Studio Code window now if still open.

---

### Step 3: Configure the agent to use Azure OpenAI with Microsoft Foundry
> Microsoft Foundry & Azure OpenAI are acting as the LLM provider for your agent. When users make requests to your agent, the requests are routed to this LLM provider for processing and response.
1. Locate the `.env.example` file and open it. 
2. Right click on the file `.env.example` and rename it to `.env`
3. Fill the 3 fields with your Azure OpenAI Key, URI, and Deployment name from the prework.
>    **Example** <br>
>   AZURE_OPENAI_API_KEY  =  5kiBiDOuzD....sws7&X <br>
>   AZURE_OPENAI_ENDPOINT =  https://domain.openai.azure.com/openai/v1<br>
>   AZURE_OPENAI_DEPLOYMENT = ExampleDeploymentName
4. Save the .env file before proceeding

---

### Step 4: Bootstrap your agent.

1. Open a Terminal window in Visual Studio Code by selecting `New Terminal` from the `Terminal` section of the navigation menu at the top of Visual Studio Code. Ensure your terminal is pointed to the folder named `Zava Help Desk`
>  The agent has been pre-written for you, we will dive into implementation throughout the lab exercises. 
2. Use the following command to open the Teams CLI: 
```Powershell
teams login
```
>  Login with your Microsoft 365 test tenant account. You'll also need to login to Azure CLI, Teams CLI uses parts of Azure CLI to complete the bootstrap process.
3. Use the following command to login to the Azure CLI: 
```powershell
az login --allow-no-subscriptions
```
4. Login with the same Microsoft 365 test tenant account you've been using so far
5. Azure CLI should return a list of subscriptions in your tenant, you'll need to select one or if you are using a test tenant account you can just press **Enter**

6. Create a new app with the command: 
```powershell
teams app
```
7. Select **Create app**
8. Name your app **Zava Desk Agent**
9. In the "How should Teams deliver messages to your app" section select **Sockets**

    > Socket mode is a new way to connect your agent to Teams services without needing a public endpoint or DevTunnel. It is recommneded for development use only

10. On the **Path to redentials file** step click **Enter**, do not enter a `.env` file path. 
11. Click **Enter** again to bypass the apps description etc, we can change this later on.
12. Enter **Y** and press **Enter** again, this should begin the process of bootstrapping your agent. 
13. Once the process is complete, you should be given a set of credentials:
   > **Example**<br>
    > CLIENT_ID=00eff654f0b9-...<br>
    > CLIENT_SECRET=T0AaPr7q2xzzE6_xq...<br>
    > TENANT_ID=e7-4914-b33c-698...<br>

14. Copy the entire credential block, this includes the **Client_ID**, **Client_Secret**, and **Tenent_ID**. 
15. Open your `.env` file and replace the **Client_ID**, **Client_Secret**, and **Tenant_ID** block with the block you copied from Teams CLI
16. Save the file
17. In the terminal select **Done** then **Exit** in the Teams CLI 
18. In the VSCode terminal, install the node packages for your agent with the following command: 
```PowerShell
npm install
```
19. In the VSCode terminal run your agent with the following command: 
```Powershell
npm run dev
```
20. Once you see a `Socket Mode Ready` message in the Terminal you agent is running, in the next step we'll sideload it into Teams.
---
### Step 5: Sideload your agent and testing in Teams

1. In the terminal history you should have a link labeled **Install in Teams** copy this link
2. Open a new edge browser and navigate to `teams.microsoft.com` login with your test tenent
3. Once Teams is loaded, paste the link and click **Enter**
4. You should be met with an install dialog for your agent, click **Add** and then click **Open**. 
5. Test your agent by sending a message like `hello` or  `what can you do?`
---
### Step 6: Cleanup
1. Terminate your agent by pressing `ctrl + C` on your keyboard while in the Terminal.
2. Close any other open windows
---
<br>
<br>

# [Day 2] Exercise 1: Enable Collaboration

In this exercise you will: </br>
   1. Create mock data in your M365 Enterprise tenant
   2. Update RSC permissions for your agent
   3. Add your agent to a channel
   4. Test @mentions, thread reading, and summaries
   6. Cleanup your envrionment
   
---

### Step 1: Create mock data in your M365 Enterprise tenant

1. To test collaborative agents, we need conversations involving multiple users.
2. The script below, will create mock conversations and a Teams channel that will be used in later steps.
3. Open a new **PowerShell** window from the **Start Menu**.
4. Ensure you are in the folder named `BuildAiAgentsInTeams-main`
4. Run the following PowerShell script:
```Powershell 
.\helper_scripts\Create-TeamConversation.ps1
```
5. When prompted for details, login with your **M365 test tenant account**
6. Wait for the script to finish running, you'll see a success message once it is complete. 
---

### Step 2: Update RSC permissions for your agent
> In this step, adding RSC permissions to your agent allows it to view and interact with messages in Channels. By default, agents can only see messages where the agent has been @mentioned, RSC helps expand that to allow the agent to see all messages in a channel without granting access to every message in your organization.

1. In VSCode terminal launch the Teams CLI by running:
```powershell
teams app
``````
3. Navigate to **Select App**.
4. Select `Zava-Help-Desk`
5. Navigate to **Permissions (RSC)**. You can use ↑↓ navigate • ⏎ select
6. Select **Edit Team Permissions**.
7. Add the following permissions (See the below hint on how to add these easily) :
    - `ChannelMember.ReadWrite.Group`
   - `ChannelMessage.Read.Group`
   - `ChannelMessage.Send.Group`
> The permissions are in the 9th, 10th, and 11th positions. Press 9 to jump to the 9th position, then select that permission (using space) and the next two. Use ↑ / ↓ to navigate, Space to select each permission, and Enter to submit once all three permissions are selected.
8. Apply the RSC permissions, by entering **Y** and pressing **Enter**.

---
### Step 3: Add your agent to a channel & run your agent
> This step may seem repetitive, everytime you change permissions on your agent, it needs to be restarted and reinstalled to grant the newly added permissions. 

1. Navigate **Back** > select **Get App Details**.
2. Copy the link provided to install the agent
3. Open `teams.microsoft.com` in **Edge** and login with you M365 test tenant account
2. Select >  **Use the web app instead**.
3. Install the app in the **Ignite Demo Team**.
4. Minimize Edge and open **VS Code**
5. In the Terminal, start the server by running
```powershell
npm run dev
```
6. Wait a ~1 min until the terminal displays

   `Socket Mode Ready`
---

### Step 4: Test @mentions, thread reading, and summaries.

1. Go back to Edge and open the **General** channel in the **Ignite Team**, which already contains conversation threads.
2. In the thread titled **"Can we review the contract....."**, ask the agent to summarize the conversation and provide the next steps. Use the following prompt (press Send after typing the prompt):
``` text
@ Zava Desk Agent Can you summarize this thread and give the next steps?
```
4. The agent should acknowledge the message by replying with an emoji.
5. Once processing is complete, the agent will reply with a summary of the conversation.
---

### Step 5: Cleanup

1. After completing the tests, perform the following cleanup steps:
   - In VS Code, stop the locally running agent process by pressing **Ctrl + C** in the terminal.
   - Close any open **PowerShell** windows
   - Keep the Edge browser with Teams open
---
<br>
<br>

# [Day 2] Exercise 2: Connect the Agent to External Tools

In this exercise, you will connect the agent to an MCP server to interact with the Contract Management System.

---

### Step 1: Explore the Contract Management System
> Zava Contract Services is an MCP server running locally on your machine. Outside of this lab, you would use a public MCP server or one you create and host yourself to enable the use of available MCP tools.

1. In the `BuildAIAgentsInTeams` folder there there is a folder named `MCP Server`.
2. Open a new **PowerShell** window from the **Start** menu
3. Navigate to the folder where the `MCP Server` folder is saved
4. Run the following command: 
```PowerShell
npm install
```
5. Then run the following command: 
```PowerShell
npm run mcp
```
6. Open a new tab in PowerShell **Do not close the PowerShell tab where the MCP Server is running**
4. Run the following command: 
```PowerShell
npm run ui
```
5. Open a browser and navigate to 
```text
localhost:3000
```
3. Explore the UI of Contract Management application, make sure you can see the list of contracts.
---

### Step 2: Connect the MCP Server to the Agent
> In this step, the connection to the MCP server has been written for you (lines 20 & 21), uncommenting the code allows the agent to run the connection now that you have started the server in Step #1 above. 

1. In VSCode navigate to the **Zava Desk Agent** folder
2. Open the **index.ts** file.
3. Uncomment **lines 20 and 21** to connect the MCP server to the application.
4. Save the file (use CTRL + S).
5. Start the server by running the following command in the terminal:
```powershell
npm run dev
```
6. Wait a ~1 min until the terminal displays

`Socket Mode Ready`

---

### Step 3: Fetch Contracts from an External Source
> In this step, we are explicitly telling our agent to use the MCP tools available to it, this helps us ensure consistentcy in the lab envrionemnt. Outside of this lab, your agent will reason over request and decide whether using MCP tools makes sense in those cases. 

1. In the thread titled **"Can we review the contract....."** Ask the agent to fetch the contract details using the prompt shown below.

   ```text
   Can you fetch net-60 Contract Details from Zava System ?
   ```
> Make sure to @mention the agent and select its name from the suggestions before submitting the prompt.
3. The agent should be able to fetch the contract details from the contract management system.
---

### Step 4: Create New Contracts

1. Look for thread in the channel, created by **Alex Wilber**.
2. Ask the agent by @ mentioning, to create a new contract item using the following prompt:

   ```text 
   Can you create a new contract item for this request and update here?
   ```
3. The agent should create a new item and respond in the thread.
4. Open the UI in a separate tab to verify that the item was created successfully. Open 
    ```http
    localhost:3000
    ```
### Step 5: Cleanup

1. In VS Code, stop the locally running agent process by pressing **Ctrl + C** in the terminal.
2. You should have 2 PowerShell tabs open, before closing them, terminate the processes by pressing **Ctrl + C** in each tab. 
3. Close any remaining open tabs in Edge
---
<br>
<br>


# [Day 3] Exercise 4: Generate Interactive Adaptive Cards

In this exercise, you will enhance the agent to generate interactive Adaptive Cards in Microsoft Teams. When you @mention the agent and ask it to create a card, it will render an interactive card that users can interact with and update dynamically.

The Card will contain 5 action Items based on the Thread context, and users will be able to update the card realtime

---

### Step 1: Test Interactive Adaptive Cards
1. Open VSCode and a new terminal within VSCode, ensure you are in the Zava Help Desk folder.
2. Run your agent with the command: 
```PowerShell
npm run dev
```
3. In **Edge** navigate to 
```PowerShell
teams.microsoft.com
```
4. Navigate to the test team we created with mock data
5. Find the thread in the channel created by **Megan Bowen**.
6. @mention the agent and enter exactly `card`
7. The agent should respond with an interactive Adaptive Card.
8. Interact with the generated card by clicking the buttons. The card should update to mark the selected items as **Done**.

---

### Step 2: Explore Adaptive Card Rendering logic

1. Open the agent codebase in VS Code and navigate to `statusTrackerCard`, where the Adaptive Card rendering logic is already implemented. Review the files in this folder to understand how the functionality is organized and identify the components involved in preparing and displaying the card.
2. Open `eventHandler.ts` and look around line 62 for the logic that handles the `card` prompt. Examine how the incoming message is checked and follow the function call that routes the request to the status tracker flow.
3. Open `trackerOrchestrator.ts` and review the functions invoked by the event handler. Follow their execution order to understand how the orchestrator coordinates the flow and passes information to the card rendering components.
4. Follow the relevant calls into the rendering logic inside `statusTrackerCard`. Explore how the card's layout, content, and displayed values are assembled, then trace how the completed card is returned or sent to the conversation.

<br>
<br>


# [Day 3] Exercise 5: Send Targeted Messages from Adaptive Card Interactions

In this exercise, you will enhance the agent to send targeted messages when a user interacts with an Adaptive Card in Microsoft Teams. The response should be visible only to the user who performed the action, without notifying other participants in the conversation.

---

### Step 1: Explore the Targeted Messaging Logic

1. In VS Code, stop the running server by pressing **Ctrl + C** in the terminal.
2. Open `src\statusTrackerCard\statusTrackerCard.ts` and uncomment **line 85**.
3. The implementation for targeted messaging is already available in `src\targetedMessage\sendActionRecordedMessage.ts`.
4. Start the server by running the following command in the terminal:
```powershell
npm run dev
```
5. Wait approximately one minute for the terminal to display:
`socket ready`
---

### Step 2: Test Targeted Messages

1. Interact with the card again.
2. After the interaction, a targeted message should be posted. This message should be visible only to the user who interacted with the card.
---

<br>
<br>

# [Day 3] Exercise 6: HTML Widgets
In this exercise, you will enhance the agent to render an HTML widget to bring a custom HTML interface into a conversation.

---

> HTML widgets are a preview feature. The Teams SDK marks the related APIs as experimental, and they may change.

### Step 1: Enable Preview Features

1. On the Teams client, click the three dots (⋯) next to your profile picture, then navigate to Settings.
2. Go to About Teams and check the "Public Preview" checkbox
3. Once the box is checked, open the URL below in the same browser tab. This will refresh Teams.

   `https://teams.cloud.microsoft/?ring=ring3_6`

   Teams is now enabled for preview features.

---

### Step 2: Test the HTML widget

1. Navigate to the Ignite Demo Team
2. In any thread @mention the agent and enter exactly `widget`
3. The agent should render an HTML widget.

---

### Step 3: Explore Widget Rendering logic

1. Triggered by widget: When a channel @mention contains exactly widget after removing mentions, `eventHandler.ts:74` calls `createMcpWidgetMessage()` and sends its response.

2. Fetches data and HTML: `widgetHtmlMcp.ts:6` connects to the local MCP server at `http://127.0.0.1:3001/mcp`, calls its widget tool, and reads the HTML resource `ui://widget/active-contracts.html`.

3. Packages the Teams widget: It combines the HTML, tool output, MCP URL, and security policy into a widget/mcp-ui payload. It serializes this into an html-widget code block within an extended-Markdown Teams message.

4. Handles failures and cleanup: If connecting, fetching, or processing fails, it returns a plain-text message asking users to ensure Zava Contract Services are running. It always attempts to close the MCP client afterward.


## Conclusion and Key Takeaways

Congratulations! You've succesfully completed the lab!

In this lab you accomplished the following: 

- Built a **Microsoft Teams agent** that evolved from a local prototype into a collaborative teammate capable of working directly within Teams conversations.

- Configured an **Azure OpenAI** LLM resource on **Microsoft Foundry** and integrated the resource into your agnet. 

- Used the **Teams CLI** to create, configure, sideload, and test the agent in Microsoft Teams.

- Used **Socket Mode** to connect your agent to Teams during development.

- Enabled collaboration through **Resource-Specific Consent (RSC)** permissions, allowing the agent to participate in channels, read conversation threads, respond to @mentions, and generate contextual summaries and next steps.

- Connected the agent to an external **Contract Management System using MCP**, enabling it to retrieve contract information and create new contract records from natural-language requests.

- Implemented **Adaptive Cards** that transform conversation context into a shared five-item checklist that multiple channel members can interact with and update in real time.

- Explored how Adaptive Card events are orchestrated, rendered, and synchronized across users.

- Added **targeted messaging**, enabling the agent to acknowledge individual users' card interactions privately without notifying other channel members.

Today's lab gives you hands on experience building collabroative agents while giving you a resuable base agent you can customize to meet your business needs. 

