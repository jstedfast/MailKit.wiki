# MimeFilterBase.SaveRemainingInput Method 
 

Saves the remaining input for the next round of processing.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected void SaveRemainingInput(
	byte[] input,
	int startIndex,
	int length
)
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The input buffer.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the buffer to save.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the buffer to save, starting at *startIndex*.</dd></dl>

## Remarks
Saves the remaining input for the next round of processing.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_MimeFilterBase">MimeFilterBase Class</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />