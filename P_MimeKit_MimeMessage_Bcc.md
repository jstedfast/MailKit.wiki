# MimeMessage.Bcc Property 
 

Gets the list of addresses in the Bcc header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList Bcc { get; }
```


#### Property Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The list of addresses in the Bcc header.

## Remarks
Recipients in the Blind-Carpbon-Copy list will not be visible to the other recipients of the message.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />