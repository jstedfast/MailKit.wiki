# TrailingWhitespaceFilter.Filter Method (Byte[], Int32, Int32, Int32, Int32, Boolean)
 

Filter the specified input.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override byte[] Filter(
	byte[] input,
	int startIndex,
	int length,
	out int outputIndex,
	out int outputLength,
	bool flush
)
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the input buffer.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the input buffer, starting at *startIndex*.</dd><dt>outputIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The output index.</dd><dt>outputLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The output length.</dd><dt>flush</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, all internally buffered data should be flushed to the output buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The filtered output.

## Remarks
Filters the specified input buffer starting at the given index, spanning across the specified number of bytes.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_TrailingWhitespaceFilter">TrailingWhitespaceFilter Class</a><br /><a href="Overload_MimeKit_IO_Filters_TrailingWhitespaceFilter_Filter">Filter Overload</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />