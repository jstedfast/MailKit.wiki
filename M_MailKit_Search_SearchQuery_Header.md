# SearchQuery.Header Method 
 

**Note: This API is now obsolete.**

Match messages where the specified header contains the specified text.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use HeaderContains(string, string) instead.")]
public static HeaderSearchQuery Header(
	string field,
	string text
)
```


#### Parameters
&nbsp;<dl><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The header field to match against.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to match against.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_HeaderSearchQuery">HeaderSearchQuery</a><br />A <a href="T_MailKit_Search_HeaderSearchQuery">HeaderSearchQuery</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*field* is `null`.

-or-

*text* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*field* is empty.

-or-

*text* is empty.</td></tr></table>

## Remarks
Matches messages where the specified header contains the specified text.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />