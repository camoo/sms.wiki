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
| `datacoding`            | string        | Use `plain` when the body contains only GSM 03.38 characters, or you want non GSM 03.38 characters to be replaced. Use `unicode` to be able to send all characters. If you set `auto`, we will set `unicode` or `plain` depending on the body content. **Note:** Using `unicode` will limit the maximum number of characters tot **70** instead of **160**. If message character size exceeds the limit, messages will be concatenated, resulting in separately billed messages. Default: `plain` |
| `type`     | string        | 	The type of message. Values can be: `sms`,`binary`, or `flash`. Default: `sms` |