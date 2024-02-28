### SendPDF POST endpoint
Send a POST request to:

- Test: https://TBD.TEST.TBD/api/v1/sendPDF
- Prod: https://TBD.PROD.TBD/api/v1/sendPDF

The POST request requires a JSON body containing:

* **recipient_list**: An array of recipients containing details of each recipient, including:
  * **message_id**: UUID of message
  * **recipient_identifier**: Recipient's CPR number
  * **recipient_identifier_source**: Identifier source, currently only "CPR" is supported [Optional]
  * **recipient_firstname**: Recipient's first name
  * **recipient_lastname**: Recipient's last name
  * **recipient_address**: Street name and house numbering of recipient
  * **recipient_city**: Recipient's city of residence according to postal code, postal district
  * **recipient_postal_code**: Recipient's postal code
  * **recipient_details**: Key-value pair with recipient specific details to put on the letter [Optional]
* **template_digital**: The string identifier of the digital template to be used to generate letters
* **template_physical**: The string identifier of the physical template to be used to generate letters
* **send_date**: The date and time when the letter should be sent in the format "dd-MM-yyyy HH:mm:ss Z" (e.g. "21-02-2024 11:12:54 +0100"). If not specified, the time of the request is used. [Optional]
* **template_substitution_values**: Key-value pair with any substitution values to be used in the letters. [Optional]

Optional fields can be omitted or left with a blank value.

### Example of POST Request

```json
{
   "recipient_list":[
      {
         "message_id":"23cfcc0f-2cb3-41f0-9888-00bcc49bf8ac",
         "recipient_identifier":"1234567890",
         "identifier_source":"CPR",
         "recipient_firstname":"Niels",
         "recipient_lastname":"Nielsen",
         "recipient_address":"Nielsensvej 19",
         "recipient_city":"Aarhus C",
         "recipient_postal_code":"8000",
         "recipient_details":{
            "detail":"some details...",
            "detail2":"some other detail..."
         }
      },
      {
         "message_id":"83cfcc1f-2cb3-41f0-9888-00bcc49bf8ad",
         "recipient_identifier":"87654321",
         "identifier_source":"CVR",
         "recipient_firstname":"Jens",
         "recipient_lastname":"Jensen",
         "recipient_address":"Jensensvej 43",
         "recipient_city":"Aarhus C",
         "recipient_postal_code":"8000",
         "recipient_details":{
            "detail_1":"some detail...",
            "detail_2":"some other detail..."
         }
      }
   ],
   "template_digital":"Paamindelse_digital",
   "template_physical":"Paamindelse_fysisk",
   "send_date": "21-02-2024 11:12:54 +0100",
   "template_substitution_values":{
      "date":"2024-02-21"
   }
}
```

### Response Values

The service responds successfully with a status code `201` and a JSON value:

```json
{
  "status": "OK",
  "request_id": "3d0cd52d-7fbb-4e33-8e35-418ed6b834dc"
}
```

The `request_id` is a unique identifier assigned by the system to your request.

#### Error Values
In case of a general validation error, the service responds with a status code `400` and a JSON value as follows:
```json
{
  "status": "Failed",
  "error_code": "REQUEST_VALIDATION_FAILED",
  "error_message": "Description of validation error"
}
```

If there's an error with one or multiple recipients, the error message might include recipient-specific details:
```json
{
  "status": "Failed",
  "error_message": "Description of error",
  "error_code": "RECIPIENT_VALIDATION_FAILED",
  "recipient_errors": [
    {
      "message_id": "83cfcc1f-2cb3-41f0-9888-00bcc49bf8ad",
      "error_code": "RECIPIENT_ERROR",
      "error_message": "Description of recipient-specific error"
    }
  ]
}
```

If an error occurs, the request is wholly denied and nothing will be sent to Digital Post or Strålfors.

### Authentication
To authenticate with the service, two requirements must be met:

1. **OCES3 System Certificate**: This certificate is necessary for the TLS handshake (mutual TLS). Additionally, it identifies the calling organization and ensures proper sender specification to Digital Post/Strålfors.

2. **Whitelisted IP Address**: The calling IP address must be whitelisted by the server.

Both of these authentication processes are manual processes and can be completed by contacting a team member.