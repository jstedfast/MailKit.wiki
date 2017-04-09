# IMailFolder.OpenAsync Method (FolderAccess, CancellationToken)
 

Asynchronously open the folder using the requested folder access.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<FolderAccess> OpenAsync(
	FolderAccess access,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>access</dt><dd>Type: <a href="T_MailKit_FolderAccess">MailKit.FolderAccess</a><br />The requested folder access.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_FolderAccess">FolderAccess</a>)<br />The <a href="T_MailKit_FolderAccess">FolderAccess</a> state of the folder.

## Remarks
Asynchronously opens the folder using the requested folder access.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_OpenAsync">OpenAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />