# MimeMessage.ResentCc Property 
 

Gets the list of addresses in the Resent-Cc header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList ResentCc { get; }
```


#### Property Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The list of addresses in the Resent-Cc header.

## Remarks
The addresses in the Resent-Cc header are secondary recipients of the message and are usually not the individuals being directly addressed in the content of the message.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />