# IMailFolder.Open Method (FolderAccess, CancellationToken)
 

Open the folder using the requested folder access.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
FolderAccess Open(
	FolderAccess access,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>access</dt><dd>Type: <a href="T_MailKit_FolderAccess">MailKit.FolderAccess</a><br />The requested folder access.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_FolderAccess">FolderAccess</a><br />The <a href="T_MailKit_FolderAccess">FolderAccess</a> state of the folder.

## Remarks
Opens the folder using the requested folder access.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_Open">Open Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />