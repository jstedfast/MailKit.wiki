# Envelope.Sender Property 
 

Gets the actual sender(s) of the message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList Sender { get; }
```


#### Property Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The actual sender(s) of the message.

## Remarks
The senders may differ from the addresses in <a href="P_MailKit_Envelope_From">From</a> if the message was sent by someone on behalf of someone else.

## See Also


#### Reference
<a href="T_MailKit_Envelope">Envelope Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />