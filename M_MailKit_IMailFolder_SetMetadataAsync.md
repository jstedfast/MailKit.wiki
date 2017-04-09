# IMailFolder.SetMetadataAsync Method 
 

Asynchronously sets the specified metadata.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task SetMetadataAsync(
	MetadataCollection metadata,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="T_MailKit_MetadataCollection">MailKit.MetadataCollection</a><br />The metadata.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks
Asynchronously sets the specified metadata.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />