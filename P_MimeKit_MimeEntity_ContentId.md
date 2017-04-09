# MimeEntity.ContentId Property 
 

Gets or sets the content identifier.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string ContentId { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The content identifier.

## Remarks

The Content-Id header is used for uniquely identifying a particular entity and uses the same syntax as the Message-Id header on MIME messages.

Setting a Content-Id allows other <a href="T_MimeKit_MimePart">MimePart</a> objects within the same multipart/related container to reference this part by its unique identifier, typically by using a "cid:" URI in an HTML-formatted message body. This can be useful, for example, when the HTML-formatted message body needs to reference image attachments.


## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />