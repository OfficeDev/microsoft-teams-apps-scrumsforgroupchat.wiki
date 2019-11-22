
# [](https://github.com/OfficeDev/microsoft-teams-scrumstatus/wiki/Telemetry#telemetry)Telemetry

The Scrum Status bot web app logs telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to the respective Application Insights blade of the Azure App Services to view basic telemetry about your services, such as requests, failures, and dependency errors, custom events, traces etc. .

The bot integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).

The Teams Bot logs a few kinds of events:

The `Activity` event:

-   Basic activity info: `ActivityId`, `ActivityType`, `Event Name`
-   Basic user info: `From ID`

The `UserActivity` event:

-   Basic activity info: `ActivityId`, `ActivityType`, `Event Name`
-   Context of how it was invoked: `ConversationType`, `TeamId`

From this information you can calculate key metrics:

-   How many group chats have the Scrum Status Bot?

The `Exceptions` event:

-   Fetch data from storage error logging if any exception.
-   Save data to storage error logging if any exception.

The `customEvents` event:

-   Start scrum event
-   End scrum event