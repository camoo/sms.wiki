Most Frequent Issues
--------------------

##### Sending a message returns timeout error.

This is usually due to your web-server unable to send a request to CAMOO. Make sure the following are met:

      Either CURL is enabled for your PHP installation or the PHP option 'allow_url_fopen' is set to 1 (default).
      You have no firewalls blocking access on port 443.

##### My IP has been blocked after too many requests.
It is obvious that sending bulk data to any system is a problem! Therefore you should send a large number of SMS SEQUENTIALLY by using such as function like `sleep` after sending a number of SMS. You can also our best practice for that (_**[See Best practice](/camoo/sms/wiki/How-to-send-Bulk-SMS-from-your-script#send-sms-sequentially)**_). Or if you are using our library check our to send bulk sms through it (_**[example send bulk sms](/camoo/sms#sending-bulk-sms )**_) 