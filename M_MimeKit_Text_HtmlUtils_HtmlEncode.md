# HtmlUtils.HtmlEncode Method (Char[], Int32, Int32)
 

Encode HTML character data.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string HtmlEncode(
	char[] data,
	int startIndex,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />The character data to encode.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the character data.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of characters in the data.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />THe encoded character data.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*data* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*startIndex* and *count* do not specify a valid range in the data.</td></tr></table>

## Remarks
Encodes HTML character data.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlUtils">HtmlUtils Class</a><br /><a href="Overload_MimeKit_Text_HtmlUtils_HtmlEncode">HtmlEncode Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />