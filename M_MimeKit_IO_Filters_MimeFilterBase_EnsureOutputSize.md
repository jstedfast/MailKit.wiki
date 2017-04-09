# MimeFilterBase.EnsureOutputSize Method 
 

Ensures that the output buffer is greater than or equal to the specified size.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected void EnsureOutputSize(
	int size,
	bool keep
)
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum size needed.</dd><dt>keep</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, the current output should be preserved.</dd></dl>

## Remarks
Ensures that the output buffer is greater than or equal to the specified size.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase Class</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />