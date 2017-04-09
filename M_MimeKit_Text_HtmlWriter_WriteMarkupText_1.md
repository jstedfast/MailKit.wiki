# HtmlWriter.WriteMarkupText Method (String)
 

Write a string containing HTML markup directly to the output, without escaping special characters.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void WriteMarkupText(
	string value
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string containing HTML markup.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> has been disposed.</td></tr></table>

## Remarks
Writes a string containing HTML markup directly to the output, without escaping special characters.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlWriter">HtmlWriter Class</a><br /><a href="Overload_MimeKit_Text_HtmlWriter_WriteMarkupText">WriteMarkupText Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />