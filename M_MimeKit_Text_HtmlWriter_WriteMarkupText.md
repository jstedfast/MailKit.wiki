# HtmlWriter.WriteMarkupText Method (Char[], Int32, Int32)
 

Write a buffer containing HTML markup directly to the output, without escaping special characters.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void WriteMarkupText(
	char[] buffer,
	int index,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />The buffer containing HTML markup.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the first character to write.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of characters to write.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*index* is less than zero or greater than the length of *buffer*.

-or-

*index* and *count* do not specify a valid range in the *buffer*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> has been disposed.</td></tr></table>

## Remarks
Writes a buffer containing HTML markup directly to the output, without escaping special characters.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlWriter">HtmlWriter Class</a><br /><a href="Overload_MimeKit_Text_HtmlWriter_WriteMarkupText">WriteMarkupText Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />