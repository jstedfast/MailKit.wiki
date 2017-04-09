# DecoderFilter Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_IO_Filters_DecoderFilter">DecoderFilter</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DecoderFilter(
	IMimeDecoder decoder
)
```


#### Parameters
&nbsp;<dl><dt>decoder</dt><dd>Type: <a href="T_MimeKit_Encodings_IMimeDecoder">MimeKit.Encodings.IMimeDecoder</a><br />A specific decoder for the filter to use.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*decoder* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_IO_Filters_DecoderFilter">DecoderFilter</a> using the specified decoder.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_DecoderFilter">DecoderFilter Class</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />