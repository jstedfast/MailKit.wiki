# Multipart.Preamble Property 
 

Gets or sets the preamble.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string Preamble { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The preamble.

## Remarks
A multipart preamble appears before the first child entity of the multipart and is typically used only in the top-level multipart of the message to specify that the message is in MIME format and therefore requires a MIME compliant email application to render it correctly.

## See Also


#### Reference
<a href="T_MimeKit_Multipart">Multipart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />