# IMailFolder.GetMetadataAsync Method (MetadataTag, CancellationToken)
 

Asynchronously gets the specified metadata.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<string> GetMetadataAsync(
	MetadataTag tag,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="T_MailKit_MetadataTag">MailKit.MetadataTag</a><br />The metadata tag.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The requested metadata value.

## Remarks
Asynchronously gets the specified metadata.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetMetadataAsync">GetMetadataAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />