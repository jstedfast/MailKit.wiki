# QuotedPrintableDecoder.Decode Method (Byte, Int32, Byte)
 

Decodes the specified input into the output buffer.

**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int Decode(
	byte* input,
	int length,
	byte* output
)
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />A pointer to the beginning of the input buffer.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the input buffer.</dd><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />A pointer to the beginning of the output buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of bytes written to the output buffer.

#### Implements
<a href="M_MimeKit_Encodings_IMimeDecoder_Decode">IMimeDecoder.Decode(Byte*, Int32, Byte*)</a><br />

## Remarks

Decodes the specified input into the output buffer.

The output buffer should be large enough to hold all of the decoded input. For estimating the size needed for the output buffer, see <a href="M_MimeKit_Encodings_QuotedPrintableDecoder_EstimateOutputLength">EstimateOutputLength(Int32)</a>.


## See Also


#### Reference
<a href="T_MimeKit_Encodings_QuotedPrintableDecoder">QuotedPrintableDecoder Class</a><br /><a href="Overload_MimeKit_Encodings_QuotedPrintableDecoder_Decode">Decode Overload</a><br /><a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />