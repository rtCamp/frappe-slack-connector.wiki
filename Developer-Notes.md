# Developer Notes for Frappe-Slack Connector App
## Architecture Overview  
The Frappe-Slack Connector App is built on top of the Frappe framework and integrates with Slack's API. It consists of the following main components:  
1. Frappe DocTypes 
2. Slack API Integration 
3. Background Jobs 
4. Slack Commands  

## Key Components  
### 1. DocTypes  
- `Slack Settings`: Stores Slack API credentials and configuration 
- `Slack User Mapping`: Maps Frappe users to Slack user IDs 
- `Leave Application`: Extended to include Slack-specific fields  

### 2. Slack API Integration  
- Uses `slackclient` library for communication with Slack API 
- Implements OAuth2 flow for Slack workspace authorization  
### 3. Background Jobs  
- Daily reminder job: Sends notifications about employees on leave 
- Leave status update job: Syncs leave statuses between Frappe and Slack  

### 4. Slack Commands  
- `/apply-leave`: Initiates leave application process 
- `/approve-leave`: Allows approvers to accept leave requests 
- `/reject-leave`: Allows approvers to reject leave requests  

## API Endpoints 
- `/api/method/frappe_slack_leave.api.apply_leave` 
- `/api/method/frappe_slack_leave.api.approve_leave` 
- `/api/method/frappe_slack_leave.api.reject_leave`  

## Webhook Handlers  
- `frappe_slack_leave.webhooks.handle_slack_event`: Processes incoming Slack events  

## Configuration  Ensure the following environment variables are set: 
- `SLACK_CLIENT_ID` 
- `SLACK_CLIENT_SECRET` 
- `SLACK_SIGNING_SECRET`  

## Known Issues and Limitations  
- Rate limiting: Be aware of Slack API rate limits 
- Timezone handling: Ensure proper timezone conversion between Frappe and Slack  

## Future Improvements  
- Implement caching for frequently accessed data 
- Add support for more leave types 
- Enhance error handling and user feedback
