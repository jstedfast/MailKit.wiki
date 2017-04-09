# HtmlWriter.WriteAttribute Method (String, Char[], Int32, Int32)
 

Write the attribute to the output stream.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void WriteAttribute(
	string name,
	char[] buffer,
	int index,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The attribute name.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />A buffer containing the attribute value.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the attribute value.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of characters in the attribute value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*name* is `null`.

-or-

*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*index* is less than zero or greater than the length of *buffer*.

-or-

*index* and *count* do not specify a valid range in the *buffer*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*name* is an invalid attribute name.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> is not in a state that allows writing attributes.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MimeKit_Text_HtmlWriter">HtmlWriter</a> has been disposed.</td></tr></table>

## Remarks
Writes the attribute to the output stream.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlWriter">HtmlWriter Class</a><br /><a href="Overload_MimeKit_Text_HtmlWriter_WriteAttribute">WriteAttribute Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />