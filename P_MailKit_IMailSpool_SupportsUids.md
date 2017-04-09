# IMailSpool.SupportsUids Property 
 

Get whether or not the service supports referencing messages by UIDs.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
bool SupportsUids { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if supports uids; otherwise, `false`.

## Remarks

Not all servers support referencing messages by UID, so this property should be checked before using <a href="M_MailKit_IMailSpool_GetMessageUid">GetMessageUid(Int32, CancellationToken)</a> and <a href="M_MailKit_IMailSpool_GetMessageUids">GetMessageUids(CancellationToken)</a>.

If the server does not support UIDs, then all methods that take UID arguments along with <a href="M_MailKit_IMailSpool_GetMessageUid">GetMessageUid(Int32, CancellationToken)</a> and <a href="M_MailKit_IMailSpool_GetMessageUids">GetMessageUids(CancellationToken)</a> will fail.


## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />