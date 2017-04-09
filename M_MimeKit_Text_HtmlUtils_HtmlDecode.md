# HtmlUtils.HtmlDecode Method (TextWriter, String)
 

Decode HTML character data.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static void HtmlDecode(
	TextWriter output,
	string data
)
```


#### Parameters
&nbsp;<dl><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a> to output the result.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The character data to decode.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*output* is `null`.

-or-

*data* is `null`.</td></tr></table>

## Remarks
Decodes HTML character data.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlUtils">HtmlUtils Class</a><br /><a href="Overload_MimeKit_Text_HtmlUtils_HtmlDecode">HtmlDecode Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />