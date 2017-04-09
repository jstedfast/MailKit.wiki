# TextPart Class
 

A Textual MIME part.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_MimePart">MimeKit.MimePart</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.TextPart<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class TextPart : MimePart
```

The TextPart type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart__ctor">TextPart()</a></td><td>
Initializes a new instance of the TextPart class with a Content-Type of text/plain.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart__ctor_3">TextPart(String)</a></td><td>
Initializes a new instance of the TextPart class with the specified text subtype.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart__ctor_1">TextPart(MimeEntityConstructorArgs)</a></td><td>
Initializes a new instance of the TextPart class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart__ctor_2">TextPart(TextFormat)</a></td><td>
Initializes a new instance of the TextPart class with the specified text format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart__ctor_4">TextPart(String, Object[])</a></td><td>
Initializes a new instance of the TextPart class with the specified text subtype.</td></tr></table>&nbsp;
<a href="#textpart-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentBase">ContentBase</a></td><td>
Gets or sets the base content URI.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentDisposition">ContentDisposition</a></td><td>
Gets or sets the content disposition.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimePart_ContentDuration">ContentDuration</a></td><td>
Gets or sets the duration of the content if available.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentId">ContentId</a></td><td>
Gets or sets the content identifier.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentLocation">ContentLocation</a></td><td>
Gets or sets the content location.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimePart_ContentMd5">ContentMd5</a></td><td>
Gets or sets the md5sum of the content.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_MimePart_ContentObject">ContentObject</a></td><td>
Gets or sets the MIME content.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimePart_ContentTransferEncoding">ContentTransferEncoding</a></td><td>
Gets or sets the content transfer encoding.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentType">ContentType</a></td><td>
Gets the type of the content.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_MimePart_FileName">FileName</a></td><td>
Gets or sets the name of the file.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_Headers">Headers</a></td><td>
Gets the list of headers.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_IsAttachment">IsAttachment</a></td><td>
Gets a value indicating whether this <a href="T_MimeKit_MimePart">MimePart</a> is an attachment.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_TextPart_IsFlowed">IsFlowed</a></td><td>
Gets whether or not this text part contains flowed text.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_TextPart_IsHtml">IsHtml</a></td><td>
Gets whether or not this text part contains HTML.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_TextPart_IsPlain">IsPlain</a></td><td>
Gets whether or not this text part contains plain text.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_TextPart_IsRichText">IsRichText</a></td><td>
Gets whether or not this text part contains RTF.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_TextPart_Text">Text</a></td><td>
Gets the decoded text content.</td></tr></table>&nbsp;
<a href="#textpart-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart_Accept">Accept</a></td><td>
Dispatches to the specific visit method for this MIME entity.
 (Overrides <a href="M_MimeKit_MimePart_Accept">MimePart.Accept(MimeVisitor)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_ComputeContentMd5">ComputeContentMd5</a></td><td>
Computes the MD5 checksum of the content.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_GetBestEncoding_1">GetBestEncoding(EncodingConstraint, CancellationToken)</a></td><td>
Calculates the most efficient content encoding given the specified constraint.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_GetBestEncoding">GetBestEncoding(EncodingConstraint, Int32, CancellationToken)</a></td><td>
Calculates the most efficient content encoding given the specified constraint.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart_GetText">GetText(String)</a></td><td>
Gets the decoded text content using the provided charset to override the charset specified in the Content-Type parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart_GetText_1">GetText(Encoding)</a></td><td>
Gets the decoded text content using the provided charset encoding to override the charset specified in the Content-Type parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimePart_OnHeadersChanged">OnHeadersChanged</a></td><td>
Called when the headers change in some way.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_Prepare">Prepare</a></td><td>
Prepare the MIME entity for transport using the specified encoding constraints.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_RemoveHeader">RemoveHeader</a></td><td>
Removes the header.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_SetHeader">SetHeader(String, Byte[])</a></td><td>
Sets the header using the raw value.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_SetHeader_1">SetHeader(String, String)</a></td><td>
Sets the header.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart_SetText">SetText(String, String)</a></td><td>
Sets the text content and the charset parameter in the Content-Type header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_TextPart_SetText_1">SetText(Encoding, String)</a></td><td>
Sets the text content and the charset parameter in the Content-Type header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MimeKit_MimeEntity">MimeEntity</a>.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_TryInit">TryInit</a></td><td>
Tries to use the given object to initialize the appropriate property.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_VerifyContentMd5">VerifyContentMd5</a></td><td>
Verifies the Content-Md5 value against an independently computed md5sum.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_5">WriteTo(Stream, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_7">WriteTo(String, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_4">WriteTo(Stream, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_6">WriteTo(String, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_1">WriteTo(FormatOptions, Stream, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_3">WriteTo(FormatOptions, String, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_2">WriteTo(FormatOptions, String, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_WriteTo">WriteTo(FormatOptions, Stream, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimePart">MimePart</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr></table>&nbsp;
<a href="#textpart-class">Back to Top</a>

## Remarks

Unless overridden, all textual parts parsed by the <a href="T_MimeKit_MimeParser">MimeParser</a>, such as text/plain or text/html, will be represented by a TextPart.

For more information about text media types, see section 4.1 of <a href="https://tools.ietf.org/html/rfc2046#section-4.1">rfc2046</a>.


## Examples

**C#**<br />
``` C#
/// <summary>
/// Visits a MimeMessage and generates HTML suitable to be rendered by a browser control.
/// </summary>
class HtmlPreviewVisitor : MimeVisitor
{
    List<MultipartRelated> stack = new List<MultipartRelated> ();
    List<MimeEntity> attachments = new List<MimeEntity> ();
    readonly string tempDir;
    string body;

    /// <summary>
    /// Creates a new HtmlPreviewVisitor.
    /// </summary>
    /// <param name="tempDirectory">A temporary directory used for storing image files.</param>
    public HtmlPreviewVisitor (string tempDirectory)
    {
        tempDir = tempDirectory;
    }

    /// <summary>
    /// The list of attachments that were in the MimeMessage.
    /// </summary>
    public IList<MimeEntity> Attachments {
        get { return attachments; }
    }

    /// <summary>
    /// The HTML string that can be set on the BrowserControl.
    /// </summary>
    public string HtmlBody {
        get { return body ?? string.Empty; }
    }

    protected override void VisitMultipartAlternative (MultipartAlternative alternative)
    {
        // walk the multipart/alternative children backwards from greatest level of faithfulness to the least faithful
        for (int i = alternative.Count - 1; i >= 0 && body == null; i--)
            alternative[i].Accept (this);
    }

    protected override void VisitMultipartRelated (MultipartRelated related)
    {
        var root = related.Root;

        // push this multipart/related onto our stack
        stack.Add (related);

        // visit the root document
        root.Accept (this);

        // pop this multipart/related off our stack
        stack.RemoveAt (stack.Count - 1);
    }

    // look up the image based on the img src url within our multipart/related stack
    bool TryGetImage (string url, out MimePart image)
    {
        UriKind kind;
        int index;
        Uri uri;

        if (Uri.IsWellFormedUriString (url, UriKind.Absolute))
            kind = UriKind.Absolute;
        else if (Uri.IsWellFormedUriString (url, UriKind.Relative))
            kind = UriKind.Relative;
        else
            kind = UriKind.RelativeOrAbsolute;

        try {
            uri = new Uri (url, kind);
        } catch {
            image = null;
            return false;
        }

        for (int i = stack.Count - 1; i >= 0; i--) {
            if ((index = stack[i].IndexOf (uri)) == -1)
                continue;

            image = stack[i][index] as MimePart;
            return image != null;
        }

        image = null;

        return false;
    }

    // Save the image to our temp directory and return a "file://" url suitable for
    // the browser control to load.
    // Note: if you'd rather embed the image data into the HTML, you can construct a
    // "data:" url instead.
    string SaveImage (MimePart image, string url)
    {
        string fileName = url.Replace (':', '_').Replace ('\\', '_').Replace ('/', '_');

        string path = Path.Combine (tempDir, fileName);

        if (!File.Exists (path)) {
            using (var output = File.Create (path))
                image.ContentObject.DecodeTo (output);
        }

        return "file://" + path.Replace ('\\', '/');
    }

    // Replaces <img src=...> urls that refer to images embedded within the message with
    // "file://" urls that the browser control will actually be able to load.
    void HtmlTagCallback (HtmlTagContext ctx, HtmlWriter htmlWriter)
    {
        if (ctx.TagId == HtmlTagId.Image && !ctx.IsEndTag && stack.Count > 0) {
            ctx.WriteTag (htmlWriter, false);

            // replace the src attribute with a file:// URL
            foreach (var attribute in ctx.Attributes) {
                if (attribute.Id == HtmlAttributeId.Src) {
                    MimePart image;
                    string url;

                    if (!TryGetImage (attribute.Value, out image)) {
                        htmlWriter.WriteAttribute (attribute);
                        continue;
                    }

                    url = SaveImage (image, attribute.Value);

                    htmlWriter.WriteAttributeName (attribute.Name);
                    htmlWriter.WriteAttributeValue (url);
                } else {
                    htmlWriter.WriteAttribute (attribute);
                }
            }
        } else if (ctx.TagId == HtmlTagId.Body && !ctx.IsEndTag) {
            ctx.WriteTag (htmlWriter, false);

            // add and/or replace oncontextmenu="return false;"
            foreach (var attribute in ctx.Attributes) {
                if (attribute.Name.ToLowerInvariant () == "oncontextmenu")
                    continue;

                htmlWriter.WriteAttribute (attribute);
            }

            htmlWriter.WriteAttribute ("oncontextmenu", "return false;");
        } else {
            // pass the tag through to the output
            ctx.WriteTag (htmlWriter, true);
        }
    }

    protected override void VisitTextPart (TextPart entity)
    {
        TextConverter converter;

        if (body != null) {
            // since we've already found the body, treat this as an attachment
            attachments.Add (entity);
            return;
        }

        if (entity.IsHtml) {
            converter = new HtmlToHtml {
                HtmlTagCallback = HtmlTagCallback
            };
        } else if (entity.IsFlowed) {
            var flowed = new FlowedToHtml ();
            string delsp;

            if (entity.ContentType.Parameters.TryGetValue ("delsp", out delsp))
                flowed.DeleteSpace = delsp.ToLowerInvariant () == "yes";

            converter = flowed;
        } else {
            converter = new TextToHtml ();
        }

        body = converter.Convert (entity.Text);
    }

    protected override void VisitTnefPart (TnefPart entity)
    {
        // extract any attachments in the MS-TNEF part
        attachments.AddRange (entity.ExtractAttachments ());
    }

    protected override void VisitMessagePart (MessagePart entity)
    {
        // treat message/rfc822 parts as attachments
        attachments.Add (entity);
    }

    protected override void VisitMimePart (MimePart entity)
    {
        // realistically, if we've gotten this far, then we can treat this as an attachment
        // even if the IsAttachment property is false.
        attachments.Add (entity);
    }
}
```


## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />