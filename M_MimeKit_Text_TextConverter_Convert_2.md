# TextConverter.Convert Method (TextReader, Stream)
 

Convert the contents of *reader* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and writes the resulting text to *destination*.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public virtual void Convert(
	TextReader reader,
	Stream destination
)
```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br />The text reader.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The destination stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*reader* is `null`.

-or-

*destination* is `null`.</td></tr></table>

## Remarks
Converts the contents of *reader* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and writes the resulting text to *destination*.

## See Also


#### Reference
<a href="T_MimeKit_Text_TextConverter">TextConverter Class</a><br /><a href="Overload_MimeKit_Text_TextConverter_Convert">Convert Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />