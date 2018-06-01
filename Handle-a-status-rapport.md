Handle a status rapport
------------------------

Status rapports are requests that are sent to your platform through a GET request. The requests holds information about the status of a message that you have sent through our API. status rapports are only provided for messages that have configured their status rapport url.

ATTRIBUTES


| Attribute     | Type          | Description  |
| ------------- |:-------------:|:-----:|
| id            | string        | An unique random ID which is created on the CAMOO platform and is returned upon creation of the object. |
| recipient     | string        | The recipient where this status rapport applies to. |
| status        | string        | The status of the message sent to the recipient. Possible values: `scheduled`, `sent`, `buffered`, `delivered`, `expired`, `anddelivery_failed` |
| statusDatetime| datetime      | The time of this status in RFC3339 format date('Y-m-d H:i:s') |


REQUEST

    GET http://your-own.url/script?id=b9389ur787874487486844&recipient=237612345678&status=delivered&statusDatetime=2016-11-05 13:35:35
    
RESPONSE

    200 OK
 
 Your platform should respond with a 200 OK HTTP header.