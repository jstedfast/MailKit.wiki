# ParserOptions.CharsetEncoding Property 
 

Gets or sets the charset encoding to use as a fallback for 8bit headers.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Encoding CharsetEncoding { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a><br />The charset encoding.

## Remarks
<a href="M_MimeKit_Utils_Rfc2047_DecodeText">DecodeText(ParserOptions, Byte[])</a> and <a href="M_MimeKit_Utils_Rfc2047_DecodePhrase">DecodePhrase(ParserOptions, Byte[])</a> use this charset encoding as a fallback when decoding 8bit text into unicode. The first charset encoding attempted is UTF-8, followed by this charset encoding, before finally falling back to iso-8859-1.

## See Also


#### Reference
<a href="T_MimeKit_ParserOptions">ParserOptions Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />