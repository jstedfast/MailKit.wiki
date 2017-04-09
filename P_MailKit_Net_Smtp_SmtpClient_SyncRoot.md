# SmtpClient.SyncRoot Property 
 

Gets an object that can be used to synchronize access to the SMTP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override Object SyncRoot { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The lock object.

#### Implements
<a href="P_MailKit_IMailService_SyncRoot">IMailService.SyncRoot</a><br />

## Remarks

Gets an object that can be used to synchronize access to the SMTP server.

When using the non-Async methods from multiple threads, it is important to lock the SyncRoot object for thread safety when using the synchronous methods.


## See Also


#### Reference
<a href="T_MailKit_Net_Smtp_SmtpClient">SmtpClient Class</a><br /><a href="N_MailKit_Net_Smtp">MailKit.Net.Smtp Namespace</a><br />