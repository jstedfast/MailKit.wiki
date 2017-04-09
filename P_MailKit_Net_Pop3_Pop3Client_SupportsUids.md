# Pop3Client.SupportsUids Property 
 

Gets whether or not the <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> supports referencing messages by UIDs.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override bool SupportsUids { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if supports UIDs; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMailSpool_SupportsUids">IMailSpool.SupportsUids</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client</a> is not authenticated.</td></tr></table>

## Remarks

Not all servers support referencing messages by UID, so this property should be checked before using <a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageUid">GetMessageUid(Int32, CancellationToken)</a> and <a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageUids">GetMessageUids(CancellationToken)</a>.

If the server does not support UIDs, then all methods that take UID arguments along with <a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageUid">GetMessageUid(Int32, CancellationToken)</a> and <a href="M_MailKit_Net_Pop3_Pop3Client_GetMessageUids">GetMessageUids(CancellationToken)</a> will fail.


## See Also


#### Reference
<a href="T_MailKit_Net_Pop3_Pop3Client">Pop3Client Class</a><br /><a href="N_MailKit_Net_Pop3">MailKit.Net.Pop3 Namespace</a><br />