# MimeFilterBase.Filter Method (Byte[], Int32, Int32, Int32, Int32)
 

Filters the specified input.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public byte[] Filter(
	byte[] input,
	int startIndex,
	int length,
	out int outputIndex,
	out int outputLength
)
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the input buffer.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes of the input to filter.</dd><dt>outputIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the output in the returned buffer.</dd><dt>outputLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the output buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The filtered output.

#### Implements
<a href="M_MimeKit_IO_Filters_IMimeFilter_Filter">IMimeFilter.Filter(Byte[], Int32, Int32, Int32, Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*input* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *length* do not specify a valid range in the *input* byte array.</td></tr></table>

## Remarks
Filters the specified input buffer starting at the given index, spanning across the specified number of bytes.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase Class</a><br /><a href="Overload_MimeKit_IO_Filters_MimeFilterBase_Filter">Filter Overload</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />