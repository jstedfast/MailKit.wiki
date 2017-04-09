# HtmlScriptDataToken.WriteTo Method 
 

Write the HTML script data to a <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override void WriteTo(
	TextWriter output
)
```


#### Parameters
&nbsp;<dl><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />The output.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*output* is `null`.</td></tr></table>

## Remarks
Writes the HTML script data to a <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>, encoding it if it isn't already encoded.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlScriptDataToken">HtmlScriptDataToken Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />