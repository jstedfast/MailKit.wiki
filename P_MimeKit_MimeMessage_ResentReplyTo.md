# MimeMessage.ResentReplyTo Property 
 

Gets the list of addresses in the Resent-Reply-To header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList ResentReplyTo { get; }
```


#### Property Value
Type: <a href="T_MimeKit_InternetAddressList">InternetAddressList</a><br />The list of addresses in the Resent-Reply-To header.

## Remarks

When the list of addresses in the Resent-Reply-To header is not empty, it contains the address(es) where the author(s) of the resent message prefer that replies be sent.

When the list of addresses in the Resent-Reply-To header is empty, replies should be sent to the mailbox(es) specified in the Resent-From header.


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />