# MimeMessage.Sender Property 
 

Gets or sets the address in the Sender header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MailboxAddress Sender { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_MailboxAddress">MailboxAddress</a><br />The address in the Sender header.

## Remarks
The sender may differ from the addresses in <a href="P_MimeKit_MimeMessage_From">From</a> if the message was sent by someone on behalf of someone else.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />