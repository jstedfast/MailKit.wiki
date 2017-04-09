# TextConverter.Convert Method (Stream, TextWriter)
 

Convert the contents of *source* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and uses the *writer* to write the resulting text.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public virtual void Convert(
	Stream source,
	TextWriter writer
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The source stream.</dd><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />The text writer.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*source* is `null`.

-or-

*writer* is `null`.</td></tr></table>

## Remarks
Converts the contents of *source* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and uses the *writer* to write the resulting text.

## See Also


#### Reference
<a href="T_MimeKit_Text_TextConverter">TextConverter Class</a><br /><a href="Overload_MimeKit_Text_TextConverter_Convert">Convert Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />