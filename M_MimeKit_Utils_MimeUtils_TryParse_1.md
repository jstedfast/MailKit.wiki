# MimeUtils.TryParse Method (String, ContentEncoding)
 

Tries to parse the value of a Content-Transfer-Encoding header.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static bool TryParse(
	string text,
	out ContentEncoding encoding
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to parse.</dd><dt>encoding</dt><dd>Type: <a href="T_MimeKit_ContentEncoding">MimeKit.ContentEncoding</a><br />The parsed encoding.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the encoding was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Parses a Content-Transfer-Encoding header value.

## See Also


#### Reference
<a href="T_MimeKit_Utils_MimeUtils">MimeUtils Class</a><br /><a href="Overload_MimeKit_Utils_MimeUtils_TryParse">TryParse Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />