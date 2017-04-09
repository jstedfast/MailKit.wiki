# MimePart.ContentMd5 Property 
 

Gets or sets the md5sum of the content.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string ContentMd5 { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The md5sum of the content.

## Remarks

The Content-MD5 header specifies the base64-encoded MD5 checksum of the content in its canonical format.

For more information, see <a href="https://tools.ietf.org/html/rfc1864">rfc1864</a>.


## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />