# IMailFolder.GetMetadata Method (MetadataTag, CancellationToken)
 

Gets the specified metadata.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
string GetMetadata(
	MetadataTag tag,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="T_MailKit_MetadataTag">MailKit.MetadataTag</a><br />The metadata tag.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The requested metadata value.

## Remarks
Gets the specified metadata.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetMetadata">GetMetadata Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />