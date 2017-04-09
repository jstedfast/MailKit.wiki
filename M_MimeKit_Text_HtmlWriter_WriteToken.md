# HtmlWriter.WriteToken Method 
 

Write a token to the output stream.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void WriteToken(
	HtmlToken token
)
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="T_MimeKit_Text_HtmlToken">MimeKit.Text.HtmlToken</a><br />The HTML token.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*token* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> has been disposed.</td></tr></table>

## Remarks
Writes a token that was emitted by the <a href="T_MimeKit_Text_HtmlTokenizer">HtmlTokenizer</a> to the output stream.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlWriter">HtmlWriter Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />