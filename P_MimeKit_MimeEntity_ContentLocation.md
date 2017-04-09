# MimeEntity.ContentLocation Property 
 

Gets or sets the content location.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Uri ContentLocation { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a><br />The content location or `null`.

## Remarks

The Content-Location header specifies the URI for a MIME entity and can be either absolute or relative.

Setting a Content-Location URI allows other <a href="T_MimeKit_MimePart">MimePart</a> objects within the same multipart/related container to reference this part by URI. This can be useful, for example, when constructing an HTML message body that needs to reference image attachments.

For more information, see <a href="https://tools.ietf.org/html/rfc2110">rfc2110</a>.


## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />