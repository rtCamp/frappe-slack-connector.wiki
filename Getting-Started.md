## Installation and Setup
This is a walkthrough for the initial configuration step you would require to get your own Slack bot with Frappe!  
Follow the steps once you have finished installation of `frappe-slack-connector` in your Frappe installation.

_**NOTE**: All the tokens, names and 'secrets' are for demonstration purposes only. They were created for this documentation and are not valid._

### Step 1: Create a Slack App

To begin integrating the Frappe Slack connector with your Slack workspace, head over to the [Slack App Dashboard](https://api.slack.com/apps) and create a new app.

<img width="1134" alt="Create new app" src="https://github.com/user-attachments/assets/9b064091-7c93-44d6-b4da-4064c6fbe775">

### Step 2: Create from Scratch

On the next screen, select **From Scratch** to create a custom app.

<img width="518" alt="Select from scratch" src="https://github.com/user-attachments/assets/569161a7-609d-4e72-9029-d6cac2b3ea9a">

### Step 3: Choose Your Workspace

Choose the App name and the Slack workspace where you want the app to be installed.

<img width="516" alt="Select workspace" src="https://github.com/user-attachments/assets/4f6c18c8-fd94-48cc-a72c-82e6b709a4fd">

### Step 4: App Creation Complete

Once your app is created, you will be directed to the app's **Basic Information** page where you can find the App Credentials.   
You will need the **Signing Secret** from this page in Step 13. Keep it private.

<img width="1122" alt="App details" src="https://github.com/user-attachments/assets/b30bc195-802d-4811-add7-8028ce9e28ad">

### Step 5: Setup Interactivity

For handling interactivity such as Slack actions or modals, open **Interactivity & Shortcuts**, turn Interactivity **On** and enter your Frappe site's URL as the Request URL.  
The URL should be: `https://<your_domain_here>/api/method/frappe_slack_connector.api.slack_interactions.event`

<img width="1000" alt="Interactivity switched on with the Frappe request URL" src="images/slack-app-interactivity.png">

### Step 6: Configure Slash Commands

To allow users to apply for leaves via a Slack command, go to **Slash Commands** and create a command.

<img width="1000" alt="Slash commands page" src="images/slack-app-slash-commands.png">

### Step 7: Create the Command

Define the command you want to use, for example `/apply-leave`, and point it at your Frappe site.  
The URL should be: `https://<your_domain_here>/api/method/frappe_slack_connector.api.slash_leave.slash_leave`

<img width="722" alt="Create new command" src="https://github.com/user-attachments/assets/e4687046-47a6-4503-853e-2004a9acee01">

### Step 8: Customize the App Appearance

From *Basic Information* tab in sidebar, you can customize the appearance of the app by uploading an icon, app name, and other display preferences.

<img width="773" alt="Customize appearance" src="https://github.com/user-attachments/assets/bded17ba-3c58-4d0f-a956-25b1b8ea7363">

### Step 9: Configure OAuth Scopes

Before the app can be installed it needs permissions on your workspace. Navigate to **OAuth & Permissions** in the sidebar and scroll to **Scopes**.

Add these **Bot Token Scopes**:
- `channels:read`
- `chat:write`
- `commands`
- `groups:read` (needed since v1.1.0 so the channel sync and the attendance channel lookup can see private channels)
- `users:read`
- `users:read.email`

`channels:history` and `groups:history` are optional and only needed if you let the app read channel messages.

<img width="1000" alt="Bot Token Scopes section" src="images/slack-app-scopes-1.png">
<img width="1000" alt="Full list of bot token scopes" src="images/slack-app-scopes-2.png">

### Step 10: Install the App

Go to **Install App** in the sidebar and click **Install to Workspace** (or **Reinstall** after changing scopes).   
You will be prompted to approve the app for your workspace by clicking **Allow**.

<img width="856" alt="Allow access" src="https://github.com/user-attachments/assets/5994c44c-5af7-4fb3-9c0f-967e4d50700a">

_NOTE_: You have to reinstall the app every time the OAuth scopes are changed. The existing bot token keeps working after a reinstall.

### Step 11: Get the Bot Token

Once installed, the **Install App** page shows the **Bot User OAuth Token** (starts with `xoxb-`). This is what Frappe uses to talk to Slack.

<img width="1000" alt="Installed App Settings page with the bot token" src="images/slack-app-install.png">

### Step 12: Invite the bot to your channels

The bot needs to be a member of every channel it posts to (attendance, celebrations, workload). Mention the app in the channel, or use `/invite @YourAppName`, and Slack will add it.

### Step 13: Fill in Slack Settings in Frappe

Open **Slack Settings** in your Frappe site (search for it in the awesomebar) and fill in:
- **Bot Auth Token**: the `xoxb-` token from Step 11
- **Signing Secret**: from Basic Information (Step 4)
- **App Token**: not used currently, you can leave it empty or paste the bot token again
- **Attendance Channel ID**: the channel where the daily attendance summary is posted. The channel ID (`C…`, from the channel details in Slack) is preferred; a channel name also works but costs an extra lookup
- **Time**: when the attendance summary should be posted

Save, then click **Send Test Message** to confirm the bot can post to the attendance channel.

<img width="1000" alt="Slack Settings: Slack App and Leave Settings sections" src="images/slack-settings.png">

Further down the same page you can switch on the optional features: timesheet reminders, resource allocation updates, and the birthday and work anniversary announcements (channel, time and optional Email Templates for the message text).

<img width="1000" alt="Slack Settings: Celebrations section" src="images/slack-settings-celebrations.png">

### Step 14: Sync users

Click **Sync Slack Data** at the top of Slack Settings. The app matches Frappe users to Slack members by email and stores the Slack user ID on `User Meta`.   
Users that could not be matched are listed in the `Error Log` ("Users not found in ERPNext" / "Employees not found in Slack"). The same sync runs nightly.

<img width="1381" alt="Integration complete" src="https://github.com/user-attachments/assets/89b30c92-9e78-41b2-93fe-bb6cdfada9af">

---

Following these steps will allow you to integrate the Frappe Slack connector successfully and start using it for leave management directly within Slack!

## Running Locally
For running the app locally, you'd want to use [ngrok](https://ngrok.com/) and use a free tunnel to connect Slack with your localhost.  
Also, look into our other dev-tools for developing, debugging and hosting frappe apps: [frappe-manager](https://github.com/rtcamp/frappe-manager)
