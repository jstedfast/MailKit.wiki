# IMailSpool.DeleteMessagesAsync Method (Int32, Int32, CancellationToken)
 

Asynchronously mark the specified range of messages for deletion.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task DeleteMessagesAsync(
	int startIndex,
	int count,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the first message to mark for deletion.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of messages to mark for deletion.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks
Messages marked for deletion are not actually deleted until the session is cleanly disconnected (see <a href="M_MailKit_IMailService_Disconnect">Disconnect(Boolean, CancellationToken)</a>).

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_DeleteMessagesAsync">DeleteMessagesAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />