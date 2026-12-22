# Using Webhooks

Webhooks are POST requests to specified endpoints with a content type of `application/json`. Webhook calls must complete within 3 seconds.

Below are example payloads:

### Verification Message

Triggered upon creating a Contact Method of type Webhook.

```
{
    "AppName": "GoAlert",
    "Type": "Verification",
    "Code": "283917"
}
```

### Test Message

Triggered on the profile page by clicking "Send Test".

```
{
    "AppName": "GoAlert",
    "Type": "Test"
}
```

### Schedule On-Call Users

Sent when a schedule's on-call notification rule runs and has a Webhook destination. A rule can run when the on-call users change or at a configured time. The payload lists everyone currently on call; `Users` is an empty array if no one is on call.

```json
{
    "AppName": "GoAlert",
    "Type": "ScheduleOnCallUsers",
    "Users": [
        {
            "ID": "d0ac1ea5-035c-4d9b-9aa6-09435287ecd2",
            "Name": "Example User",
            "URL": "https://goalert.example.com/users/d0ac1ea5-035c-4d9b-9aa6-09435287ecd2"
        }
    ],
    "ScheduleID": "3043de4a-4129-4cf5-92f9-06d86c3108fb",
    "ScheduleName": "Example Schedule",
    "ScheduleURL": "https://goalert.example.com/schedules/3043de4a-4129-4cf5-92f9-06d86c3108fb"
}
```

### Alert

Triggered for notification of a single alert.

```
{
    "AppName": "GoAlert",
    "Type": "Alert",
    "AlertID": 79685,
    "Summary": "Example Summary",
    "Details": "Example Details..."
    "Meta": {
        "example_field": "example_value",
        "example_field2": "example_value2"
    }
}
```

### Alert Bundles

Triggered for notification of multiple alerts for a given service.

- Message Bundles must be enabled by an administrator

```
{
    "AppName": "GoAlert",
    "Type": "AlertBundle",
    "ServiceID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "ServiceName": "Example Service",
    "Count": 6
}
```

### Status Updates

Triggered for notification of a single alert status update.

- Recipient must enable Alert Status Updates from their Profile

```
{
    "AppName": "GoAlert",
    "Type": "AlertStatus",
    "AlertID": 79694,
    "LogEntry": "Closed via test integration (Generic API)"
}
```
