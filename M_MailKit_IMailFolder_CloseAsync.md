# IMailFolder.CloseAsync Method 
 

Asynchronously close the folder, optionally expunging the messages marked for deletion.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task CloseAsync(
	bool expunge = false,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>expunge (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, expunge.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks
Asynchronously closes the folder, optionally expunging the messages marked for deletion.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />