# IMailFolder.CreateAsync Method (String, Boolean, CancellationToken)
 

Asynchronously create a new subfolder with the given name.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IMailFolder> CreateAsync(
	string name,
	bool isMessageFolder,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the folder to create.</dd><dt>isMessageFolder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the folder will be used to contain messages; otherwise `false`.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_IMailFolder">IMailFolder</a>)<br />The created folder.

## Remarks
Asynchronously creates a new subfolder with the given name.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_CreateAsync">CreateAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />