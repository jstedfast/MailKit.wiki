# IMailSpool.DeleteMessageAsync Method (String, CancellationToken)
 

**Note: This API is now obsolete.**

Asynchronously mark the specified message for deletion.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use DeleteMessageAsync (int index, CancellationToken cancellationToken) instead.")]
Task DeleteMessageAsync(
	string uid,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The UID of the message.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks
Messages marked for deletion are not actually deleted until the session is cleanly disconnected (see <a href="M_MailKit_IMailService_Disconnect">Disconnect(Boolean, CancellationToken)</a>).

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_DeleteMessageAsync">DeleteMessageAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />