# IMailSpool.DeleteMessages Method (IList(String), CancellationToken)
 

**Note: This API is now obsolete.**

Mark the specified messages for deletion.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use DeleteMessages (IList<int> index, CancellationToken cancellationToken) instead.")]
void DeleteMessages(
	IList<string> uids,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The UIDs of the messages.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

## Remarks
Messages marked for deletion are not actually deleted until the session is cleanly disconnected (see <a href="M_MailKit_IMailService_Disconnect">Disconnect(Boolean, CancellationToken)</a>).

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_DeleteMessages">DeleteMessages Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />