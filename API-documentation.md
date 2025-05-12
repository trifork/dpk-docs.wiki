### SendPDF POST endpoint
Send a POST request to:

- Test: [https://dpk.test.tcs.trifork.cloud/api/v1/sendPDF](https://dpk.test.tcs.trifork.cloud/api/v1/sendPDF)
- Prod: [https://dpk.prod.trifork.cloud/api/v1/sendPDF](https://dpk.prod.trifork.cloud/api/v1/sendPDF)

### Get Message Status GET endpoint

This endpoint can be used to get the __current__ status of a message.

The endpoint can be reached at `api/v1/message-status` and takes `messageId` as a query parameter, specifying the message to find status of.

The reply will be in JSON format:
```json
{
    "status": "Success",
    "result": {
        "messageId": "6dcbd8f8-cb0e-475a-848b-fe45516b5a22",
        "status": "DELIVERED",
        "date": "2025-05-12 10:45:00"
    }
}
```

### Get Messages of Status GET endpoint

This endpoint can be used to get the __current__ status of all messages that were sent to the service in the specified time period.

The endpoint can be reached at `api/v1/messages-of-status`.

### Authentication
To authenticate with the service, two requirements must be met:

1. **System Certificate**: This certificate is necessary for the TLS handshake (mutual TLS).

2. **Whitelisted IP Address**: The calling IP address must also be whitelisted by the server.

Both of these authentication processes are manual processes and can be completed by contacting a team member.