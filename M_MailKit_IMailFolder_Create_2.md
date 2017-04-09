# IMailFolder.Create Method (String, IEnumerable(SpecialFolder), CancellationToken)
 

Create a new subfolder with the given name.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
IMailFolder Create(
	string name,
	IEnumerable<SpecialFolder> specialUses,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the folder to create.</dd><dt>specialUses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_SpecialFolder">SpecialFolder</a>)<br />A list of special uses for the folder being created.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_IMailFolder">IMailFolder</a><br />The created folder.

## Remarks
Creates a new subfolder with the given name.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_Create">Create Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />