# MimeVisitor Class
 

Represents a visitor for MIME trees.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.MimeVisitor<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract class MimeVisitor
```

The MimeVisitor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor__ctor">MimeVisitor</a></td><td>
Initializes a new instance of the MimeVisitor class</td></tr></table>&nbsp;
<a href="#mimevisitor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeVisitor_Visit">Visit(MimeEntity)</a></td><td>
Dispatches the entity to one of the more specialized visit methods in this class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeVisitor_Visit_1">Visit(MimeMessage)</a></td><td>
Dispatches the message to one of the more specialized visit methods in this class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPgpEncrypted">VisitApplicationPgpEncrypted</a></td><td>
Visit the application/pgp-encrypted MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPgpSignature">VisitApplicationPgpSignature</a></td><td>
Visit the application/pgp-signature MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPkcs7Mime">VisitApplicationPkcs7Mime</a></td><td>
Visit the application/pkcs7-mime MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitApplicationPkcs7Signature">VisitApplicationPkcs7Signature</a></td><td>
Visit the application/pkcs7-signature MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitBody">VisitBody</a></td><td>
Visit the body of the message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitChildren">VisitChildren</a></td><td>
Visit the children of a <a href="T_MimeKit_Multipart">Multipart</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessage">VisitMessage</a></td><td>
Visit the message contained within a message/rfc822 or message/news MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessageDeliveryStatus">VisitMessageDeliveryStatus</a></td><td>
Visit the message/delivery-status MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessageDispositionNotification">VisitMessageDispositionNotification</a></td><td>
Visit the message/disposition-notification MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessagePart">VisitMessagePart</a></td><td>
Visit the message/rfc822 or message/news MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMessagePartial">VisitMessagePartial</a></td><td>
Visit the message/partial MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMimeEntity">VisitMimeEntity</a></td><td>
Visit the abstract MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMimeMessage">VisitMimeMessage</a></td><td>
Visit the MIME message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMimePart">VisitMimePart</a></td><td>
Visit the abstract MIME part entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipart">VisitMultipart</a></td><td>
Visit the abstract multipart MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartAlternative">VisitMultipartAlternative</a></td><td>
Visit the multipart/alternative MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartEncrypted">VisitMultipartEncrypted</a></td><td>
Visit the multipart/encrypted MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartRelated">VisitMultipartRelated</a></td><td>
Visit the multipart/related MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartReport">VisitMultipartReport</a></td><td>
Visit the multipart/report MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeVisitor_VisitMultipartSigned">VisitMultipartSigned</a></td><td>
Visit the multipart/signed MIME entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitTextPart">VisitTextPart</a></td><td>
Visit the text-based MIME part entity.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_MimeVisitor_VisitTnefPart">VisitTnefPart</a></td><td>
Visit the Microsoft TNEF MIME part entity.</td></tr></table>&nbsp;
<a href="#mimevisitor-class">Back to Top</a>

## Remarks
This class is designed to be inherited to create more specialized classes whose functionality requires traversing, examining or copying a MIME tree.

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