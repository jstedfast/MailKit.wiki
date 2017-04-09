# HtmlWriter Constructor (Stream, Encoding)
 

Initializes a new instance of the <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HtmlWriter(
	Stream stream,
	Encoding encoding
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The output stream.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The encoding to use for the output.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*stream* is `null`.

-or-

*encoding* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a>.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlWriter">HtmlWriter Class</a><br /><a href="Overload_MimeKit_Text_HtmlWriter__ctor">HtmlWriter Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />