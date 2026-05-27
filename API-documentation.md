# API Endpoints

- Test: [https://dpk.sds-dpk-test.test1.tcs.trifork.dev](https://dpk.sds-dpk-test.test1.tcs.trifork.dev)
- Prod: [https://dpk.sds-dpk-prod.prod1.tcs.trifork.dev](https://dpk.sds-dpk-prod.prod1.tcs.trifork.dev)

With the following services:

* [SendPDF](https://github.com/trifork/dpk-docs/wiki/API-Function:-Send-PDF): `/api/v1/sendPDF`
* [Get Messages](https://github.com/trifork/dpk-docs/wiki/API-Function:-Get-Message-Status): `api/v1/messages-status`
* [Get Messages of Status](https://github.com/trifork/dpk-docs/wiki/API-Function:-Get-Messages-of-Status): `api/v1/messages-of-status`

# Authentication
To authenticate with the service, two requirements must be met:

1. **System Certificate**: This certificate is necessary for the TLS handshake (mutual TLS). A copy of the certificate should be sent to a team member at Trifork, since the it will also need to be whitelisted by the service.
2. **Whitelisted IP Address**: The calling IP address must also be whitelisted by the server.

Both of these authentication processes are manual processes and can be completed by contacting a team member.