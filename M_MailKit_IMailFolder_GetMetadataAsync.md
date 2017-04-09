# IMailFolder.GetMetadataAsync Method (MetadataOptions, IEnumerable(MetadataTag), CancellationToken)
 

Asynchronously gets the specified metadata.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<MetadataCollection> GetMetadataAsync(
	MetadataOptions options,
	IEnumerable<MetadataTag> tags,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MailKit_MetadataOptions">MailKit.MetadataOptions</a><br />The metadata options.</dd><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_MetadataTag">MetadataTag</a>)<br />The metadata tags.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_MetadataCollection">MetadataCollection</a>)<br />The requested metadata.

## Remarks
Asynchronously gets the specified metadata.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetMetadataAsync">GetMetadataAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />