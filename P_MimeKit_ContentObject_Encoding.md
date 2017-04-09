# ContentObject.Encoding Property 
 

Gets or sets the content encoding.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ContentEncoding Encoding { get; }
```


#### Property Value
Type: <a href="T_MimeKit_ContentEncoding">ContentEncoding</a><br />The content encoding.

#### Implements
<a href="P_MimeKit_IContentObject_Encoding">IContentObject.Encoding</a><br />

## Remarks
If the <a href="T_MimeKit_MimePart">MimePart</a> was parsed from an existing stream, the encoding will be identical to the <a href="P_MimeKit_MimePart_ContentTransferEncoding">ContentTransferEncoding</a>, otherwise it will typically be <a href="T_MimeKit_ContentEncoding">Default</a>.

## See Also


#### Reference
<a href="T_MimeKit_ContentObject">ContentObject Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />