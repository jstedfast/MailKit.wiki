# HtmlWriter.WriteAttributeName Method (HtmlAttributeId)
 

Write the attribute name to the output stream.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void WriteAttributeName(
	HtmlAttributeId id
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_MimeKit_Text_HtmlAttributeId">MimeKit.Text.HtmlAttributeId</a><br />The attribute identifier.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*id* is not a valid HTML attribute identifier.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> is not in a state that allows writing attributes.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> has been disposed.</td></tr></table>

## Remarks
Writes the attribute name to the output stream.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlWriter">HtmlWriter Class</a><br /><a href="Overload_MimeKit_Text_HtmlWriter_WriteAttributeName">WriteAttributeName Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />