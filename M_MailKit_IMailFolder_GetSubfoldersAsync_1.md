# IMailFolder.GetSubfoldersAsync Method (Boolean, CancellationToken)
 

Asynchronously get the subfolders.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IEnumerable<IMailFolder>> GetSubfoldersAsync(
	bool subscribedOnly = false,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>subscribedOnly (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, only subscribed folders will be listed.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MailKit_IMailFolder">IMailFolder</a>))<br />The subfolders.

## Remarks
Asynchronously gets the subfolders.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetSubfoldersAsync">GetSubfoldersAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />