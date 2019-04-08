# Send SMS SEQUENTIALLY
```
$iCount = 0;
 $asError = []; // save errors
 $axMsgSent = []; //save sucessfuly sent numbers
 $batch_loop = 2;
 $iBatch = 1;
 $asDestinationNumbers =['237612345678', '237698765432']; // numbers can be fetched from Database
 
 foreach ($asDestinationNumbers as $xNumber ) { 
     $iCount++;
     $oMessage = \Camoo\Sms\Message::create('YOUR_API_KEY', 'YOUR_API_SECRET');
     $oMessage->from ='YourCompany';
     $oMessage->datacoding ='auto'; // possible values: plain,text,unicode or auto
     $oMessage->type ='sms';
     $oMessage->message ='Hello Kmer World! Déjà vu!';
     $oMessage->to = $xNumber;
     $xResPonse = $oMessage->send();
     if( $xResPonse  !== true ){
         $asError[] = $xNumber;
     } else { 
         $axMsgSent[] = $xNumber;
     } 
     if ($iCount === $batch_loop) { 
         $batch_loop = $batch_loop + $iBatch;
         @sleep(5);
     } 
     echo ".";
 }
```
# Recommendation for developers
It is obvious that sending bulk data to any system is a problem!

Reason why we recommend to our API clients to send bulk SMS using an inteligent cron job as follows:

- create an SQL table that will contain the list of contacts for a message X

- create an SQL table where temporarily messages will be stored.

Write your cron command queue file that retrieves all contacts from the contact table and message from the message table and sends them SEQUENTIALLY (_**[See example above](/camoo/sms/wiki/How-to-send-Bulk-SMS-from-your-script#send-sms-sequentially)**_). Normally the sending of messages on our sms routes is instantaneous and with this technique, you are sure to enjoy this speed of sending.

- Have a sort of PID-File that prevents the execution of the send cron file, if there is a current shipment

- After sending the message to all contacts, disable or delete the message from the temporary table, to prevent the system to send it again!

- Delete the PID-FILE to allow other further sending again