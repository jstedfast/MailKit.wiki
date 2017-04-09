# DateUtils.TryParseDateTime Method (String, DateTimeOffset)
 

**Note: This API is now obsolete.**

Tries to parse the given input buffer into a new <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> instance.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use TryParse (string text, out DateTimeOffset date) instead.")]
public static bool TryParseDateTime(
	string text,
	out DateTimeOffset date
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The input text.</dd><dt>date</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />The parsed date.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the date was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Parses an rfc822 date and time from the specified text.

## See Also


#### Reference
<a href="T_MimeKit_Utils_DateUtils">DateUtils Class</a><br /><a href="Overload_MimeKit_Utils_DateUtils_TryParseDateTime">TryParseDateTime Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />