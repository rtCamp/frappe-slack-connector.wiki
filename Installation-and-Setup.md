## Frappe Slack Connector Installation Walkthrough

### Step 1: Create a Slack App

To begin integrating the Frappe Slack connector with your Slack workspace, head over to the [Slack App Dashboard](https://api.slack.com/apps) and create a new app.

<img width="1134" alt="Create new app" src="https://github.com/user-attachments/assets/9b064091-7c93-44d6-b4da-4064c6fbe775">

### Step 2: Create from Scratch

On the next screen, select **From Scratch** to create a custom app.

<img width="518" alt="Select from scratch" src="https://github.com/user-attachments/assets/569161a7-609d-4e72-9029-d6cac2b3ea9a">

### Step 3: Choose Your Workspace

Choose the Slack workspace where you want the app to be installed.

<img width="516" alt="Select workspace" src="https://github.com/user-attachments/assets/4f6c18c8-fd94-48cc-a72c-82e6b709a4fd">

### Step 4: App Creation Complete

Once your app is created, you will be directed to the app's dashboard where you can find all the essential details.

<img width="1122" alt="App details" src="https://github.com/user-attachments/assets/b30bc195-802d-4811-add7-8028ce9e28ad">

### Step 5: Setup Interactivity

For handling interactivity such as Slack actions or modals, enter your Frappe app's URL in the **Interactivity** section.

<img width="1020" alt="Enter interactivity URL" src="https://github.com/user-attachments/assets/6c303ea6-b625-4f71-b35f-36e2c6729f2c">

### Step 6: Configure Slash Commands

To allow users to apply for leaves via a Slack command, go to **Slash Commands** and add your custom command.

<img width="1117" alt="Slash commands" src="https://github.com/user-attachments/assets/9f5827a6-a7cd-487e-b75b-0e6088bd9fac">

### Step 7: Create the Command

Define the command you want to use, for example `/apply_leave`, and configure it according to your Frappe app’s endpoint.

<img width="722" alt="Create new command" src="https://github.com/user-attachments/assets/e4687046-47a6-4503-853e-2004a9acee01">

### Step 8: Customize the App Appearance

You can customize the appearance of the app by uploading an icon, app name, and other display preferences.

<img width="773" alt="Customize appearance" src="https://github.com/user-attachments/assets/bded17ba-3c58-4d0f-a956-25b1b8ea7363">

### Step 9: Install the App in Your Workspace

Once all configurations are done, click on **Install App** to add it to your workspace.

<img width="1008" alt="Install app" src="https://github.com/user-attachments/assets/c0e7d155-dd97-404a-963b-f58334999810">

### Step 10: Configure OAuth Scopes

In the **OAuth & Permissions** section, add the required scopes such as `chat:write`, `commands`, and any others your app needs to function correctly.

<img width="728" alt="OAuth scopes" src="https://github.com/user-attachments/assets/bd0027ff-4091-42f8-8ea3-7374fd889cd0">

### Step 11: Reinstall the App

After adding scopes, install or reinstall the app to the workspace. You will be prompted to approve the app for your workspace by clicking **Allow**.

<img width="856" alt="Allow access" src="https://github.com/user-attachments/assets/5994c44c-5af7-4fb3-9c0f-967e4d50700a">

### Step 12: Get the Bot Token

Once installed, you will receive a bot token that will be used to authenticate requests between Slack and your Frappe app.

<img width="1087" alt="Bot token" src="https://github.com/user-attachments/assets/8cb9dea7-ec11-4b88-a71d-ab8df3b7bd5d">

### Step 13: Update OAuth When Needed

Whenever you make changes to your OAuth scopes, remember to reinstall the app in your workspace to apply the updates.

<img width="1072" alt="Reinstall after OAuth changes" src="https://github.com/user-attachments/assets/fe227761-002e-4ef2-87f4-f10653ed04b0">

### Step 14: Sync Slack Settings with Frappe

In your Frappe app's settings, update the Slack configurations with the token and sync the settings with Slack.

<img width="1344" alt="Slack settings sync" src="https://github.com/user-attachments/assets/20356962-8605-494c-b53c-29d0069bae6b">

### Step 15: Completion

Once the integration is complete, you will see a confirmation similar to the one below.

<img width="1381" alt="Integration complete" src="https://github.com/user-attachments/assets/89b30c92-9e78-41b2-93fe-bb6cdfada9af">

---

Following these steps will allow you to integrate the Frappe Slack connector successfully and start using it for leave management directly within Slack!