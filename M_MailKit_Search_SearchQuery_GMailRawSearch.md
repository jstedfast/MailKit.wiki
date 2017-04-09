# SearchQuery.GMailRawSearch Method 
 

Match messages using the GMail search expression.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static TextSearchQuery GMailRawSearch(
	string expression
)
```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The raw GMail search text.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_TextSearchQuery">TextSearchQuery</a><br />A <a href="T_MailKit_Search_TextSearchQuery">TextSearchQuery</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*expression* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*expression* is empty.</td></tr></table>

## Remarks
This search term can only be used with GMail.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />