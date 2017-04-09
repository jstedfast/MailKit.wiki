# MailSpool.SupportsUids Property 
 

Get whether or not the service supports referencing messages by UIDs.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract bool SupportsUids { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if supports uids; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMailSpool_SupportsUids">IMailSpool.SupportsUids</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_MailSpool">MailSpool</a> has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MailKit_MailSpool">MailSpool</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_MailSpool">MailSpool</a> is not authenticated.</td></tr></table>

## Remarks

Not all servers support referencing messages by UID, so this property should be checked before using <a href="M_MailKit_MailSpool_GetMessageUid">GetMessageUid(Int32, CancellationToken)</a> and <a href="M_MailKit_MailSpool_GetMessageUids">GetMessageUids(CancellationToken)</a>.

If the server does not support UIDs, then all methods that take UID arguments along with <a href="M_MailKit_MailSpool_GetMessageUid">GetMessageUid(Int32, CancellationToken)</a> and <a href="M_MailKit_MailSpool_GetMessageUids">GetMessageUids(CancellationToken)</a> will fail.


## See Also


#### Reference
<a href="T_MailKit_MailSpool">MailSpool Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />