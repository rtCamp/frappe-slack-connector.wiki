## Development Overview
The Frappe Slack Connector App is built on top of the Frappe framework and integrates with Slack's API via Slack's own [Bolt framework](https://api.slack.com/bolt). It targets Frappe / ERPNext / Frappe HR **version-16** (`required_apps = ["frappe/erpnext", "frappe/hrms"]`). Some features light up only when [next-pms](https://github.com/rtCamp/next-pms) is installed; they check for it at runtime and stay quiet otherwise.

## Code Layout

| Path | What lives there |
|---|---|
| `api/` | Whitelisted endpoints: the Slack webhooks (`slack_interactions.event`, `slash_leave`, `slash_timesheet`), the Desk-side actions (`sync_slack_settings`, `test_slack_channel`, `auth.connect_slack`) |
| `slack/app.py` | `SlackIntegration`: builds the Bolt `App` from Slack Settings, verifies request signatures, looks up users by email, resolves channel names to IDs, lists channels |
| `slack/interactions/` | One handler per Slack interaction: `submit_leave` (modal submit), `approve_leave` (Approve / Reject buttons), `timesheet_modal`, `timesheet_filters`, `submit_timesheet` |
| `override/leave_application.py` | The `doc_events` handlers for `Leave Application` (approver DM, applicant DM, attendance thread reply, summary refresh) |
| `tasks/` | Scheduler jobs: `attendance_summary`, `celebrations`, `send_daily_reminder`, `workload_reminder` |
| `db/` | Query helpers (`employee`, `leave_application`, `timesheet`, `user_meta`); `approve_leave` / `reject_leave` live here |
| `helpers/` | `generate_error_log`, `send_http_response`, date formatting, string utils |
| `fixtures/` | Custom Fields (module *Frappe Slack Connector*) and a Property Setter on Leave Application, exported with `bench export-fixtures` |
| `tests/` | Unit tests, mirroring the package layout |

## Key Components

### 1. DocTypes
- `Slack Settings` (Single): credentials (`slack_bot_token`, `slack_signing_token`, `slack_app_token`, all Password fields), the attendance channel and time, and the switches and settings for the optional features (timesheet reminders, resource allocation updates, celebrations). Hidden fields stamp what was already sent so the `all` jobs do not repeat themselves: `last_attendance_date`, `last_attendance_msg_ts`, `last_attendance_channel_id`, `last_timesheet_notification_date`, `last_celebrations_date`.
- `User Meta`: one row per Frappe user. Custom fields `custom_slack_userid` and `custom_slack_username` hold the Slack mapping; filled by the user sync or by **Connect Slack** on the User form.
- `Slack Channel`: workspace channels (`channel_id` is unique) kept by the channel sync; other apps link to it (next-pms links a Project to a Slack Channel).
- `Slack Department`: child table used by Slack Settings to restrict timesheet reminders to selected departments.
- `Leave Application` (Frappe HR): no override class, only hooks and custom fields. `custom_slack_applicant_channel` / `custom_slack_applicant_msg_ts` point at the applicant's DM, `custom_slack_attendance_reply_channel` / `custom_slack_attendance_reply_ts` / `custom_slack_attendance_reply_text` at the reply posted in the attendance thread. They let later events edit those Slack messages instead of posting new ones.

### 2. Slack API Integration
- [slack-bolt](https://api.slack.com/bolt) (and its `slack_sdk` client) for every call to Slack. The methods used are `chat.postMessage`, `chat.update`, `views.open` / `views.update` / `views.push`, `users.list`, `users.lookupByEmail` and `conversations.list`.
- Classic request URLs (webhooks) rather than [Socket Mode](https://api.slack.com/apis/socket-mode). The site must be reachable from Slack.
- A single bot token installed on the workspace; there is no per-user OAuth flow.
- [Block Kit](https://api.slack.com/block-kit) for all messages and modals.
- `SlackIntegration.resolve_channel_id()` accepts either a channel ID or a channel name. Names are resolved through a paginated `conversations.list` (public and private, hence the `groups:read` scope), so store IDs in Slack Settings where you can.

### 3. Leave Application lifecycle (`doc_events`)
| Event | What happens |
|---|---|
| `after_insert` | Approver DM with Approve / Reject / Open in ERP buttons, applicant confirmation DM, and if the leave covers today and the summary was already posted, a reply in the attendance thread plus an in-place refresh of the summary. All three are enqueued `after_commit`. Rows created by Data Import are not announced. |
| `on_update`, `on_update_after_submit` | Status changes made from the Desk (approve, reject): the applicant DM is rewritten with the decision, the thread reply is struck through when the leave no longer counts, the summary is refreshed. |
| `on_cancel`, `on_discard`, `on_trash` | Same clean-up: strike through the thread reply, refresh the summary, tell the applicant. |
| `before_validate`, `before_update_after_submit`, `before_cancel` | Restore the Slack reference fields from the database so a save from a stale form cannot blank them. |

The Approve / Reject buttons go through `slack/interactions/approve_leave.py`, which runs as the approver (`frappe.set_user`), re-reads the leave first and refuses a stale click when the leave was already decided from the Desk. The Frappe HR workflow is used (`apply_workflow`) when the site has the rtCamp leave workflow fields, otherwise a plain save and submit. A failure rolls back and the approver sees the Frappe message in a modal; a failure *after* the decision was committed (for example Slack refusing the `chat.update`) is reported as such and not rolled back.

### 4. Background Jobs (`scheduler_events`)
| Schedule | Job | Notes |
|---|---|---|
| `all` | `tasks.attendance_summary.attendance_channel` | Posts the attendance summary once per working day after the configured time. Skips weekends and company holidays (unless someone on another holiday list is on leave). Stamps `last_attendance_*` with a direct `set_single_value`. |
| `all` | `tasks.celebrations.celebrations_channel` | Posts birthdays and work anniversaries once a day after `celebrations_time`. Off unless `send_celebration_updates` is set. |
| `hourly` | `tasks.send_daily_reminder.send_reminder` | Timesheet reminder DMs for the selected departments (needs next-pms for hours worked). |
| `cron 0 8 * * *` / `30 7 * * *` | `tasks.workload_reminder.send_daily_workload_reminder` / `send_weekly_workload_reminder` | Resource allocation posts; return early unless next-pms is installed. |
| `weekly` | `api.sync_slack_settings.sync_slack_job` | Maps Frappe users to Slack users by email into `User Meta`. |
| `daily` | `api.sync_slack_settings.sync_slack_channels_job` | Refreshes `Slack Channel`. |

The `all` jobs run every scheduler tick (a few minutes) because a cron slot cannot follow a time configured in a Single doctype; each checks its "already sent today" stamp and the configured time and returns otherwise.

## API Endpoints
Called from the Desk, all require a logged-in user.
- `frappe_slack_connector.api.sync_slack_settings.sync_slack_data` (POST): enqueue the user sync. Needs write on Slack Settings.
- `frappe_slack_connector.api.sync_slack_settings.sync_slack_channels` (POST): enqueue the channel sync.
- `frappe_slack_connector.api.test_slack_channel.test_channel`: post a test message to the attendance channel (the **Send Test Message** button).
- `frappe_slack_connector.api.auth.connect_slack`: look up one user by email on Slack and store the ID on their `User Meta` (the **Connect Slack** button on the User form).

Useful from the shell:
```bash
# post the summary now, ignoring the "already sent today" stamp
bench --site <site> execute frappe_slack_connector.tasks.attendance_summary.send_notification --args "['Employees on leave today']"
# post today's celebrations now
bench --site <site> execute frappe_slack_connector.tasks.celebrations.send_celebrations
```

## Webhook Handlers
Set these as request URLs in the Slack app (see [Getting Started](Getting-Started)). All of them verify the Slack signature before doing anything and answer `403` otherwise.
- `/api/method/frappe_slack_connector.api.slack_interactions.event`: entry point for every interaction. `block_actions` are routed by `block_id` (`daily_reminder_button`, `half_day_checkbox`, `project_block` / `task_block` for the timesheet modal, everything else is a leave Approve / Reject); `view_submission` is routed by `callback_id` (`timesheet_modal`, otherwise the leave modal). An `action_id` that starts with `ignore` is acknowledged and dropped (used for the *Open in ERP* link button).
- `/api/method/frappe_slack_connector.api.slash_leave.slash_leave`: `/apply-leave`, opens the leave modal.
- `/api/method/frappe_slack_connector.api.slash_timesheet.slash_timesheet`: `/timesheet`, opens the timesheet modal (next-pms).

## Configuration
Everything is read from the `Slack Settings` doctype at runtime (`SlackIntegration.__init__`); nothing comes from `site_config.json` or environment variables.
- **Bot Auth Token**: the `xoxb-` token from the Slack app's Install App page. Required.
- **Signing Secret**: from the Slack app's Basic Information page, used to verify incoming requests. Required.
- **App Token**: reserved, not used by any feature; the settings validation only checks that it is non-empty.
- **Attendance Channel ID**: channel ID (preferred) or name. Optional for the client to build; each feature that posts to it validates it.

## Security
The Frappe-Slack Connector app utilizes Slack's signing secret to authenticate incoming requests, ensuring they originate from Slack. This process involves Slack creating a unique signature for each request using the signing secret, which is then included in the request headers along with a timestamp.

When the app receives a request, it recreates the signature using the same method as Slack, combining the request body, timestamp, and the app's stored signing secret. The app then compares this recreated signature with the one provided in the request headers. If they match, it confirms the request's authenticity. This verification process is crucial for maintaining the security of the integration, preventing unauthorized access or tampering with the app's functionality.

It's important to keep the signing secret secure and implement additional safeguards, such as checking the request's timestamp to prevent replay attacks.
We implemented a time check to prevent replay attacks (e.g., reject requests older than 5 minutes).
And used constant-time comparison (`hmac.compare_digest()`) to prevent timing attacks.

Slack-side actions run as the Slack user mapped in `User Meta` (`frappe.set_user`), so Frappe permissions apply exactly as they would in the Desk.

For more details, read [Slack docs](https://api.slack.com/authentication/verifying-requests-from-slack)

_**NOTE**: Keep your signing secret secure and never expose it publicly._

## Running the tests
```bash
bench --site <site> set-config allow_tests true
bench --site <site> run-tests --app frappe_slack_connector
```
CI (`.github/workflows/unit-tests.yml`) does the same on a fresh version-16 bench with ERPNext and Frappe HR. `ruff` (line length 120) and pre-commit run in the `linters` workflow; commit messages follow Conventional Commits (`semantic-commits` workflow).

## Debugging
Errors from Frappe are handled and shown in Slack UI. Apart from that, internal errors are logged in `Error Log List` that you can access from the `awesomebar` in frappe navbar. (You can invoke it with `Cmd + G`). Slack-related entries have titles starting with `Slack:`.  
For more indulged debugging, you can use [vscode-debugger](https://github.com/rtCamp/Frappe-Manager/wiki/code#fm-code) that comes with our own [frappe manager](https://github.com/rtCamp/Frappe-Manager).

Common things to check:
- `invalid_auth` in the Error Log: the bot token is wrong or the app was uninstalled from the workspace.
- `missing_scope`: add the scope in OAuth & Permissions and reinstall the app.
- `not_in_channel`: invite the bot to the channel.
- Buttons in Slack show a warning icon: Slack could not reach the request URL (site down, maintenance mode, wrong URL).
- Nothing posted at the configured time: the scheduler must be enabled on the site and the `all` event must run; after upgrading the app, restart the workers so the new hooks load.

## Known Issues and Limitations
- Be mindful of Slack API rate limits, requests may fail if a lot of requests are made concurrently
- In case Slack is unable to connect with Frappe, due to firewall or other restrictions, things can break with status code `417 Expectation Failed` and `curl-error`/`dispatch-failed` if it is unable to correctly invoke the method. Make sure the application is hosted and is publicly accessible from Slack.
- The approver DM is only rewritten when the decision is taken from its own buttons; a leave approved from the Desk updates the applicant DM and the attendance thread but leaves the approver's message as it was.
- The channel sync fails with a duplicate `channel_id` when a channel was renamed in Slack and an older `Slack Channel` row still holds the same ID; delete the stale row.

## Future Improvements
- Store the approver DM reference so Desk decisions update it too
- Better slack events routing
