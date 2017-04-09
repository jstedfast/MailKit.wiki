# MimePart.FileName Property 
 

Gets or sets the name of the file.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string FileName { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The name of the file.

## Remarks

First checks for the "filename" parameter on the Content-Disposition header. If that does not exist, then the "name" parameter on the Content-Type header is used.

When setting the filename, both the "filename" parameter on the Content-Disposition header and the "name" parameter on the Content-Type header are set.


## Examples

**C#**<br />
``` C#
foreach (var attachment in message.Attachments) {
    if (attachment is MessagePart) {
        var fileName = attachment.ContentDisposition?.FileName :
            (attachment.ContentType.Name ?? "attached.eml");
        var rfc822 = (MessagePart) attachment;

        rfc822.Message.WriteTo (stream);
    } else {
        var part = (MimePart) attachment;
        var fileName = part.FileName;

        using (var stream = File.Create (fileName))
            part.ContentObject.DecodeTo (stream);
    }
}
```


## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />