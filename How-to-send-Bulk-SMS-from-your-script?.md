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