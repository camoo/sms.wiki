# Send SMS SEQUENTIALLY
```php
#!/usr/bin/php 
<?php
ignore_user_abort(TRUE);
set_time_limit(0);
$iCount = 0;
$asError = []; // save errors
$axMsgSent = []; //save sucessfuly sent numbers
$batch_loop = 2;
$iBatch = 1;
$asDestinationNumbers =['+237612345678', '+237698765432','...']; // numbers can be fetched from Database
 
 foreach ($asDestinationNumbers as $xNumber ) { 
     $iCount++;
      call_user_func(\Camoo\Sms\Constants::CLEAR_OBJECT); // new in version 3.1.2
     $oMessage = \Camoo\Sms\Message::create('YOUR_API_KEY', 'YOUR_API_SECRET');
     $oMessage->from ='YourCompany';
     $oMessage->message ='Hello Kmer World! Déjà vu!';
     $oMessage->to = $xNumber;
     $xResPonse = $oMessage->send();
     if (property_exists($xResPonse, 'sms') && $xResPonse->sms->code === 200) {
         $axMsgSent[] = $xNumber;
         // New in version 3.1.1
         $message_id     = \Camoo\Sms\Lib\Utils::getMessageKey($xResponse, 'message_id');
         //@TODO save message-id in the database
     } else { 
         $asError[] = $xNumber;
     } 
     if ($iCount === $batch_loop) { 
         $batch_loop = $batch_loop + $iBatch;
         @sleep(5);
     } 
     echo ".";// just to keep the script alive
 }
```
# Recommendation for developers
It is obvious that sending bulk data to any system is a problem!

Reason why we recommend to our API clients to send bulk SMS using an inteligent cron job as follows:

- create a SQL table that will contain the list of contacts for a message X

- create a SQL table where temporarily messages will be stored.

Write your cron command queue file that retrieves all contacts from the contact table and message from the message table and sends them SEQUENTIALLY (_**[See example above](/camoo/sms/wiki/How-to-send-Bulk-SMS-from-your-script#send-sms-sequentially)**_). Normally the sending of messages on our sms routes is instantaneous and with this technique, you are sure to enjoy this speed of sending.

- Have a sort of PID-File that prevents the execution of the send cron file, if there is a sending process in running

- After sending the message to all contacts, disable or delete the message from the temporary table, to prevent the system to send it again!

- Delete the PID-FILE to allow other further sending again