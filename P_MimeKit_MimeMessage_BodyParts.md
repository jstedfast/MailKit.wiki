# MimeMessage.BodyParts Property 
 

Gets the body parts of the message.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<MimeEntity> BodyParts { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_MimeEntity">MimeEntity</a>)<br />The body parts.

## Remarks
Traverses over the MIME tree, enumerating all of the <a href="T_MimeKit_MimeEntity">MimeEntity</a> objects, but does not traverse into the bodies of attached messages.

## Examples

**C#**<br />
``` C#
foreach (var bodyPart in message.BodyParts) {
    if (!bodyPart.IsAttachment)
        continue;

    if (bodyPart is MessagePart) {
        var fileName = bodyPart.ContentDisposition?.FileName :
            (bodyPart.ContentType.Name ?? "attached.eml");
        var rfc822 = (MessagePart) bodyPart;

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
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />