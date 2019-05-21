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
| `route`     | string        | The SMS route that is used to send the message. Values can be: `premium`, or `classic`. Default: `premium`. This optional parameter works only for cameroonian mobile phone numbers. When using the `classic` route you can't customize the sender |
| `reference`     | string | A client reference. It might be whatever you want to identify the your message. Max chars 32|
| `validity`     | integer| The amount of seconds, that the message is valid. If a message is not delivered within this time, the message will be discarded. Should be greater than 30 |
##### RETURNS
Returns a message object if the request was successful. If the request failed, an error object will be returned.

##### DEFINITION

```POST https://api.camoo.cm/v1/sms.json```

###### CURL EXAMPLE REQUEST

```
$ curl -X POST https://api.camoo.cm/v1/sms.json` \
-H "X-Api-Key: 592595095" \
-H "X-Api-Secret: 79b89479847b9798479494984" \
-H "User-Agent: CamooSms/ApiClient" \
-d "to=+237612345678" \
-d "from=YourCompany" \
-d "message=Hello Kmer World! Déjà vu!"
```
##### EXAMPLE RESPONSE
```
{
  "_message":"succes",
  "sms":
    {
      "message-count":1,
      "messages":[
        {
          "status":0,
          "message-id":"85071351",
          "message":"Hello Kmer World! Deja vu!",
          "to":"237612345678",
          "remaining-balance":"4290.96",
          "message-price":17,
          "client-ref":"592595095"
         }
        ],
       "code":200
    }
  }
```

###### Example PHP-cUrl
```php
$data = array(
'to' => '+237612345678',
'from' => 'YourCompany',
'message' => 'Hello Kmer World! Déjà vu!',
);

$ch = curl_init('https://api.camoo.cm/v1/sms.json');
curl_setopt($ch, CURLOPT_HTTPHEADER, array(
            'User-Agent:CamooSms/ApiClient',
            'X-Api-Key:592595095' ,
            'X-Api-Secret:79b89479847b9798479494984'
        ));
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_POST, 1);
curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($data, '', '&'));
curl_setopt($ch, CURLOPT_TIMEOUT, 30);
$json = curl_exec($ch);
$httpcode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);
if ($httpcode === 200) {
    $jsonArray = json_decode($json, true);
    print_r($jsonArray);
}
```
###### Result
```php
array (
  '_message' => 'success',
  'sms' => 
  array (
    'message-count' => 1,
    'messages' => 
    array (
      0 => 
      array (
        'status' => 0,
        'message-id' => '85071351',
        'message' => 'Hello Kmer World! Deja vu!',
        'to' => '237612345678',
        'remaining-balance' => '4290.96',
        'message-price' => 17,
        'client-ref' => '592595095',
      ),
    ),
    'code' => 200,
  ),
)
```
# GPG Entcryption
You can encrypt your message to ensure an end to end encryption of you message between your server and ours. To do so, just import  our SMS GPG key `132EC701D1F9409D`
