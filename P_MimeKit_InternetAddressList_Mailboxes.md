# InternetAddressList.Mailboxes Property 
 

Recursively gets all of the mailboxes contained within the <a href="T_MimeKit_InternetAddressList">InternetAddressList</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<MailboxAddress> Mailboxes { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The mailboxes.

## Remarks
This API is useful for collecting a flattened list of <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> recipients for use with sending via SMTP or for encrypting via S/MIME or PGP/MIME.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />