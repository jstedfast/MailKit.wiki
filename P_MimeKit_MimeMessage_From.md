# MimeMessage.From Property 
 

Gets the list of addresses in the From header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList From { get; }
```


#### Property Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The list of addresses in the From header.

## Remarks

The "From" header specifies the author(s) of the message.

If more than one <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> is added to the list of "From" addresses, the <a href="P_MimeKit_MimeMessage_Sender">Sender</a> should be set to the single <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> of the personal actually sending the message.


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />