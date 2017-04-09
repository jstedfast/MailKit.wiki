# FlowedToHtml Class
 

A flowed text to HTML converter.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Text_TextConverter">MimeKit.Text.TextConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Text.FlowedToHtml<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class FlowedToHtml : TextConverter
```

The FlowedToHtml type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_FlowedToHtml__ctor">FlowedToHtml</a></td><td>
Initializes a new instance of the FlowedToHtml class.</td></tr></table>&nbsp;
<a href="#flowedtohtml-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_Text_FlowedToHtml_DeleteSpace">DeleteSpace</a></td><td>
Get or set whether the trailing space on a wrapped line should be deleted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_DetectEncodingFromByteOrderMark">DetectEncodingFromByteOrderMark</a></td><td>
Get or set whether the encoding of the input is detected from the byte order mark or determined by the <a href="P_MimeKit_Text_TextConverter_InputEncoding">InputEncoding</a> property.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_Footer">Footer</a></td><td>
Get or set the text that will be appended to the end of the output.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_FooterFormat">FooterFormat</a></td><td>
Get or set the footer format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_Header">Header</a></td><td>
Get or set text that will be prepended to the beginning of the output.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_HeaderFormat">HeaderFormat</a></td><td>
Get or set the header format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_HtmlTagCallback">HtmlTagCallback</a></td><td>
Get or set the <a href="P_MimeKit_Text_FlowedToHtml_HtmlTagCallback">HtmlTagCallback</a> method to use for custom filtering of HTML tags and content.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_InputEncoding">InputEncoding</a></td><td>
Get or set the input encoding.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_InputFormat">InputFormat</a></td><td>
Get the input format.
 (Overrides <a href="P_MimeKit_Text_TextConverter_InputFormat">TextConverter.InputFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_InputStreamBufferSize">InputStreamBufferSize</a></td><td>
Get or set the size of the input stream buffer.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_OutputEncoding">OutputEncoding</a></td><td>
Get or set the output encoding.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_OutputFormat">OutputFormat</a></td><td>
Get the output format.
 (Overrides <a href="P_MimeKit_Text_TextConverter_OutputFormat">TextConverter.OutputFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToHtml_OutputHtmlFragment">OutputHtmlFragment</a></td><td>
Get or set whether or not the converter should only output an HTML fragment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_OutputStreamBufferSize">OutputStreamBufferSize</a></td><td>
Get or set the size of the output stream buffer.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr></table>&nbsp;
<a href="#flowedtohtml-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_Text_TextConverter_Convert_4">Convert(String)</a></td><td>
Convert text from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a>.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_FlowedToHtml_Convert">Convert(TextReader, TextWriter)</a></td><td>
Convert the contents of *reader* from the <a href="P_MimeKit_Text_FlowedToHtml_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_FlowedToHtml_OutputFormat">OutputFormat</a> and uses the *writer* to write the resulting text.
 (Overrides <a href="M_MimeKit_Text_TextConverter_Convert_3">TextConverter.Convert(TextReader, TextWriter)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_TextConverter_Convert">Convert(Stream, Stream)</a></td><td>
Convert the contents of *source* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and writes the resulting text to *destination*.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_TextConverter_Convert_1">Convert(Stream, TextWriter)</a></td><td>
Convert the contents of *source* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and uses the *writer* to write the resulting text.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_TextConverter_Convert_2">Convert(TextReader, Stream)</a></td><td>
Convert the contents of *reader* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and writes the resulting text to *destination*.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#flowedtohtml-class">Back to Top</a>

## Remarks
Used to convert flowed text (as described in rfc3676) into HTML.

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
<a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />