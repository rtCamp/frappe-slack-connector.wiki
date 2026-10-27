## Features

All screenshots below are from a test workspace running Frappe Slack Connector v1.3.0.

### Apply for leave from Slack

Type `/apply-leave` in any channel or DM. A modal collects the dates, the leave type, a reason and whether it is a half day, and creates the Leave Application in Frappe HR on submit.

<img src="images/feature-apply-leave-modal.png" width="900" alt="Apply for Leave modal opened by the /apply-leave slash command">

### Approve or reject from a DM

The leave approver gets a direct message from the app with the request details, the requested days and the applicant's balance before the request. **Approve** and **Reject** act on the Leave Application directly; **Open in ERP** links to the form. The same DM is sent when the leave is created from the Desk.

<img src="images/feature-approver-dm.png" width="900" alt="Approver DM with Approve, Reject and Open in ERP buttons">

If the leave was already decided from the Desk before the approver clicks, the buttons tell them so instead of acting twice. If the action fails (for example the approver lost permission), nothing is written and the approver sees the Frappe error in a modal.

### Applicant confirmation and decision

The applicant gets a confirmation DM when the request is created. The same message is updated in place with the decision and who took it, so the DM history stays short.

<img src="images/feature-applicant-dm-submitted.png" width="900" alt="Applicant DM confirming the leave request was submitted">

<img src="images/feature-applicant-dm-approved.png" width="900" alt="Applicant DM updated in place: Status Approved by the approver">

### Daily attendance summary with live updates

Every working day at the configured time the app posts who is on leave to the attendance channel, grouped by full day, first half and second half.

A leave applied for the same day after the post is announced as a thread reply and the summary itself is edited in place, so the channel message stays correct through the day. Cancelled, rejected or discarded leaves are struck through in the thread and removed from the summary.

<img src="images/feature-attendance-thread.png" width="900" alt="Attendance summary edited in place with a same-day leave announced in its thread">

### Birthday and work anniversary announcements

Optional. Once a day the app posts the employees whose birthday or work anniversary is today, mentioning those who have a Slack ID. The message text can be customised with an Email Template (see Slack Settings).

<img src="images/feature-celebrations.png" width="900" alt="Celebrations post listing birthdays and work anniversaries">

### Also included

- **Timesheet reminders**: a daily DM to employees in selected departments who have not filled the previous working day's timesheet (with [next-pms](https://github.com/rtCamp/next-pms)).
- **Resource allocation updates**: daily and weekly workload posts (with next-pms).
- **Slack user and channel sync**: nightly jobs map Frappe users to Slack user IDs by email and keep a `Slack Channel` list for linking projects to channels.
