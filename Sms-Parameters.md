Welcome to the Camoo sms wiki!
Camoo Sarl provides an API to send SMS messages to and from any country across the world.

Messages are identified by a unique random ID. And with this ID you can always check the status of the message through the provided endpoint.

### URI
`https://api.camoo.cm/v1/sms.json`

# Send a message

Creates a new message object. Camoo Sarl returns the created message object with each request. Per request, a max of 50 recipients can be entered.

##### REQUIRED PARAMETERS

| Attribute     | Type          | Description  |
| ------------- |:-------------:|:-----:|
| `from`     | string        | The sender of the message. This can be a telephone number (including country code) or an alphanumeric string. In case of an alphanumeric string, the maximum length is 11 characters.**Required** |
| `message`        | string        | The body of the SMS message. **Required** |
| `to`| string, array      | Recipient that sould receive the sms. You can set single recipient (string) or multiple recipients by using array. **Required** |

##### OPTIONAL PARAMETERS

| Attribute     | Type          | Description  |
| ------------- |:-------------:|:-----:|
| `datacoding`            | string        | . |
| `from`     | string        | The sender of the message. This can be a telephone number (including country code) or an alphanumeric string. In case of an alphanumeric string, the maximum length is 11 characters.**Required** |
| `message`        | string        | The body of the SMS message. **Required** |
| `to`| string, array      | Recipient that sould receive the sms. You can set single recipient (string) or multiple recipients by using array. **Required** |
