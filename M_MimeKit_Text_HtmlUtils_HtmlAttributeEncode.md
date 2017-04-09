# HtmlUtils.HtmlAttributeEncode Method (Char[], Int32, Int32, Char)
 

Encode an HTML attribute value.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string HtmlAttributeEncode(
	char[] value,
	int startIndex,
	int count,
	char quote = '"'
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />The attribute value to encode.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the attribute value.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of characters in the attribute value.</dd><dt>quote (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />The character to use for quoting the attribute value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The encoded attribute value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *count* do not specify a valid range in the value.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*quote* is not a valid quote character.</td></tr></table>

## Remarks
Encodes an HTML attribute value.

## See Also


#### Reference
<a href="T_MimeKit_Text_HtmlUtils">HtmlUtils Class</a><br /><a href="Overload_MimeKit_Text_HtmlUtils_HtmlAttributeEncode">HtmlAttributeEncode Overload</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />