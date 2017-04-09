# IContentObject Interface
 

An interface for content stream encapsulation as used by <a href="T_MimeKit_MimePart">MimePart</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public interface IContentObject
```

The IContentObject type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IContentObject_Encoding">Encoding</a></td><td>
Gets the content encoding.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IContentObject_Stream">Stream</a></td><td>
Gets the content stream.</td></tr></table>&nbsp;
<a href="#icontentobject-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_IContentObject_DecodeTo">DecodeTo</a></td><td>
Decodes the content stream into another stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IContentObject_Open">Open</a></td><td>
Opens the decoded content stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IContentObject_WriteTo">WriteTo</a></td><td>
Copies the content stream to the specified output stream.</td></tr></table>&nbsp;
<a href="#icontentobject-interface">Back to Top</a>

## Remarks
Implemented by <a href="T_MimeKit_ContentObject">ContentObject</a>.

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
<a href="N_MimeKit">MimeKit Namespace</a><br />