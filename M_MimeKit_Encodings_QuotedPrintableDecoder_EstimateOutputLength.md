# QuotedPrintableDecoder.EstimateOutputLength Method 
 

Estimates the length of the output.

**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int EstimateOutputLength(
	int inputLength
)
```


#### Parameters
&nbsp;<dl><dt>inputLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The input length.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The estimated output length.

#### Implements
<a href="M_MimeKit_Encodings_IMimeDecoder_EstimateOutputLength">IMimeDecoder.EstimateOutputLength(Int32)</a><br />

## Remarks
Estimates the number of bytes needed to decode the specified number of input bytes.

## See Also


#### Reference
<a href="T_MimeKit_Encodings_QuotedPrintableDecoder">QuotedPrintableDecoder Class</a><br /><a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />