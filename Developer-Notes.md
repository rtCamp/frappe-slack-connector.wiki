## Architecture Overview  
The Frappe Slack Connector App is built on top of the Frappe framework and integrates with Slack's API via Slack's own [Bolt framework](https://api.slack.com/bolt). It consists of the following main components:  
1. Frappe DocTypes 
2. Slack API Integration 
3. Background Jobs 

## Key Components  
### 1. DocTypes  
- `Slack Settings`: Stores Slack API credentials and configuration 
- `Slack User Meta`: Maps Frappe users to Slack user IDs 
- `Leave Application`: Overrides to include Slack-specific behaviour  

### 2. Slack API Integration  
- Uses `slack-bolt` library for communication with Slack API 
- Implements OAuth2 flow for Slack workspace authorization  
### 3. Background Jobs  
- Daily reminder job: Sends daily notifications about employees on leave 


## API Endpoints 
- `/api/method/frappe_slack_connector.api.auth.connect_slack` 
- `/api/method/frappe_slack_connector.api.test_slack_channel.test_channel` 
- `/api/method/slack_connector.api.attendance_summary.attendance_channel`  

## Webhook Handlers  
- `/api/method/frappe_slack_connector.api.slack_interactions.event`: Processes incoming Slack events  
- `/api/method/frappe_slack_connector.api.slash_leave.slash_leave`

## Configuration  Ensure the following variables are set for the app to work correctly: 
- `SLACK_BOT_TOKEN`: 
- `SLACK_CHANNEL_ID`
- `SLACK_SIGNATURE`
- `SLACK_APP_TOKEN` 
  
## Security
The Frappe-Slack Connector app utilizes Slack's signing secret to authenticate incoming requests, ensuring they originate from Slack. This process involves Slack creating a unique signature for each request using the signing secret, which is then included in the request headers along with a timestamp. 

When the app receives a request, it recreates the signature using the same method as Slack, combining the request body, timestamp, and the app's stored signing secret. The app then compares this recreated signature with the one provided in the request headers. If they match, it confirms the request's authenticity. This verification process is crucial for maintaining the security of the integration, preventing unauthorized access or tampering with the app's functionality. 

It's important to keep the signing secret secure and implement additional safeguards, such as checking the request's timestamp to prevent replay attacks.
Implement a time check to prevent replay attacks (e.g., reject requests older than 5 minutes).
Use constant-time comparison (`hmac.compare_digest()`) to prevent timing attacks.

NOTE: Keep your signing secret secure and never expose it publicly.

## Known Issues and Limitations  
- Rate limiting: Be aware of Slack API rate limits 
- Firewall and other restrictions: In case Slack is unable to connect with Frappe, make sure the application is hosted and is publicly accessible from Slack.

## Future Improvements  
- Add timesheet integration
- Better documentation
