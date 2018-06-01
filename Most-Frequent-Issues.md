Most Frequent Issues
--------------------

##### Sending a message returns timeout error.

This is usually due to your webserver unable to send a request to CAMOO. Make sure the following are met:

      Either CURL is enabled for your PHP installation or the PHP option 'allow_url_fopen' is set to 1 (default).
      You have no firewalls blocking access on port 443.