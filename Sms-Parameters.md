Welcome to the Camoo sms wiki!
Camoo Sarl provides an API to send SMS messages to and from any country across the world.

Messages are identified by a unique random ID. And with this ID you can always check the status of the message through the provided endpoint.

## URI
`https://api.camoo.cm/v1/sms.json`

ATTRIBUTES


| Attribute     | Type          | Description  |
| ------------- |:-------------:|:-----:|
| id            | string        | An unique random ID which is created on the CAMOO platform and is returned upon creation of the object. |
| recipient     | string        | The recipient where this status rapport applies to. |
| status        | string        | The status of the message sent to the recipient. Possible values: `scheduled`, `sent`, `buffered`, `delivered`, `expired`, `anddelivery_failed` |
| statusDatetime| datetime      | The time of this status in RFC3339 format date('Y-m-d H:i:s') |

