# HtmlAttribute Constructor (HtmlAttributeId, String)
 

Initializes a new instance of the <a href="T_MimeKit_Text_HtmlAttribute">HtmlAttribute</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HtmlAttribute(
	HtmlAttributeId id,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_MimeKit_Text_HtmlAttributeId">MimeKit.Text.HtmlAttributeId</a><br />The attribute identifier.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The attribute value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*id* is not a valid value.</td></tr></table>

## Remarks
Creates a new HTML attribute with the given id and value.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlAttribute">HtmlAttribute Class</a><br /><a href="Overload_MimeKit_Text_HtmlAttribute__ctor">HtmlAttribute Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />