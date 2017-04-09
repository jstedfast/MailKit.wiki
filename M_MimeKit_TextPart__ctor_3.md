# TextPart Constructor (String)
 

Initializes a new instance of the <a href="T_MimeKit_TextPart">TextPart</a> class with the specified text subtype.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public TextPart(
	string subtype
)
```


#### Parameters
&nbsp;<dl><dt>subtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media subtype.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*subtype* is `null`.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_TextPart">TextPart</a> with the specified subtype.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>
Typically the *subtype* should either be `"plain"` for plain text content or `"html"` for HTML content.

For more options, check the MIME-type registry at <a href="http://www.iana.org/assignments/media-types/media-types.xhtml#text">http://www.iana.org/assignments/media-types/media-types.xhtml#text</a></td></tr></table>

## See Also


#### Reference
<a href="T_MimeKit_TextPart">TextPart Class</a><br /><a href="Overload_MimeKit_TextPart__ctor">TextPart Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />