# IContentObject.Encoding Property 
 

Gets the content encoding.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
ContentEncoding Encoding { get; }
```


#### Property Value
Type: <a href="T_MimeKit_ContentEncoding">ContentEncoding</a><br />The encoding.

## Remarks
If the <a href="P_MimeKit_IContentObject_Stream">Stream</a> is not encoded, this value will be <a href="T_MimeKit_ContentEncoding">Default</a>. Otherwise, it will be set to the raw content encoding of the stream.

## See Also


#### Reference
<a href="T_MimeKit_IContentObject">IContentObject Interface</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />