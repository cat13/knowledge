This document explains how to create a Datadog monitor and direct its alerts to an MS Teams channel. If you're using an existing team channel that is already bound with Datadog, you can skip steps 1-4. In this case, you only need the handler name, which can be found by following step 5.

1. Under MS Teams WF Product Monitoring, create a new channel. The naming pattern is eng-monitoring-[service-name]-[optional-sub-channel].
2. Click the name of the newly created channel, then click the icon from the side panel or option-p, and select 'Manage Channel'.
3. Click the 'Edit' button next to 'Connectors', then click the 'Configure' button next to Datadog. Copy the webhook URL and click 'Save'.
4. Go to Datadog integration and search 'Team'. Click the 'Team' tile, scroll to the bottom and click 'Add Handler'. The name of the handler can be the channel name created in Step 1. Paste the webhook URL into the 'Connector URL' field and click 'Save'.
5. Go to Datadog Monitor and click 'Create New Monitor'. The left panel lists the data sources for the monitor. For example, you can use error tracking, but you can choose what alerts you want.
6. Check the documentation for the Datadog query language. The query determines the conditions that trigger a notification.
7. The 'Notify your team' section displays the alert message template. At the bottom of the message, add @teams-[handler-name]. Make sure to set the tag and priority from the 'Notify your team' section dropdown. The tag will be helpful in searching for the monitor in the future and the priority will indicate the urgency of the alert.
8. Click 'Save'. If the notification setup is correct, you should see the monitor. The status of the monitor should show the set recipient.

  

focus on tech complexity and my personal contribute.

Is it possible to split the interview into two days?