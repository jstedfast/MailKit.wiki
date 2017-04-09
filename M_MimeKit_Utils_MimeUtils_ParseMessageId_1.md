# MimeUtils.ParseMessageId Method (String)
 

Parses a Message-Id header value.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string ParseMessageId(
	string text
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to parse.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The addr-spec portion of the msg-id token.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Parses the Message-Id value, returning the addr-spec portion of the msg-id token.

## See Also


#### Reference
<a href="T_MimeKit_Utils_MimeUtils">MimeUtils Class</a><br /><a href="Overload_MimeKit_Utils_MimeUtils_ParseMessageId">ParseMessageId Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />