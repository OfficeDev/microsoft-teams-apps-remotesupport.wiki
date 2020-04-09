Most organizations have a team of remote individuals providing support to employees across the organization often distributed geographically. Support and collaboration in such instances is often ad-hoc, sub-optimal and inefficient. Common incumbent solutions include shared email-inbox where employees send in requests; a SharePoint site where requests are submitted; calling a dedicated helpline,  email or chat based messaging systems with a dedicated point person etc.
 
Remote Support Bot provides all end users (internal users seeking help from a central team) an easy interface (bot) right within Microsoft Teams to:

- Submit requests
- Edit/withdraw requests
- Notify end users about the status of their request
- Escalate to a group chat that connects them immediately with an expert allowing real time video/screen-sharing ability
- All the requests raised or created by end users will get routed to a specific/central channel which allows the members of the channel an easy interface (a bot within their teams/channel) that:
- Enables them to see in real-time all incoming requests with associated details
- Ability to start an instant chat message with the requester
- Ability to receive and act upon an incoming Teams group chat from the remote requester
- Ability to manage incoming requests within the central team (lightweight ticketing)
- Manage the list of experts who will be on-call to receive incoming Teams group chat requests


**Applicable scenarios:** Remote Support works really well for help desk scenarios. It also works well to provide quick support. Also provide centralized support to employees across the organization often distributed geographically

**Following are the features provided in Remote support**
An end-user interacting in Remote Support:

### End User Commands :

- *New Request:* An End User will be able to raise a new ticket using New request Command. Once request is submitted, user will be able to withdraw,edit the same ticket also a card with request details is sent in the team which is configured as the SME team.

[[/Images/new-request.png|New request]]

[[/Images/new-request-submitted.png|New request submit]]

[[/Images/new-request-SME-card.png|New request SME card]]

### Messaging extension for end users:
End users will be able to search and query user’ own requests through the messaging extension (ME) in the personal scope This will be useful in cases of if they want to get details regarding a particular request or escalate an active request which was not acted upon for a long time. It will have tabs for 
 - *Active*: This tab will feature only those requests whose status is not Closed/Withdrawn 
 - *Closed* : This tab will feature only those requests whose status is not Closed/Withdrawn

[[/Images/messaging-extension.png|Remote support messaging extension]]

### Messaging extension for SME:
SME users will be able to search and query requests through the messaging extension (ME). It will have tabs for 
-  *Urgent:* This tab will feature only those requests whose severity is Urgent
- *Assigned:* This tab will feature all requests whose status is marked as Assigned.
- *Unassigned:* This tab will feature all requests whose status is marked as Unassigned.

### Expert team commands :

- *Expert List* : Using this command,Expert Team will be able to see and manage on call Expert Team. Members who are a part of on-call experts list will be added to group chats for requests that have been escalated by end users.

[[/Images/messaging-extension.png|Remote support messaging extension]]

### Bot Commands
The supported BOT commands for the app are described in this section.

| **Bot Command** |**Bot Response**|
|----------------|------------------------------|
|**New Request**|EndUser will be able to create a new request.|
|**Expert List**|Members of the expert’s team will be able to manage the on-call experts list using the command  “Expert List”.|

- [Solution overview](Solution-Overview)
	- [Data stores](Data-Stores)
	- [Cost estimate](Cost-Estimates)

- Deploying the app
	- [Deployment guide](Deployment-Guide)
	- [Troubleshooting](Troubleshooting)
