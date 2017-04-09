# TextSearchQuery Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Search_TextSearchQuery">TextSearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public TextSearchQuery(
	SearchTerm term,
	string text
)
```


#### Parameters
&nbsp;<dl><dt>term</dt><dd>Type: <a href="T_MailKit_Search_SearchTerm">MailKit.Search.SearchTerm</a><br />The search term.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to match against.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*text* is empty.</td></tr></table>

## Remarks
Creates a new text-based search query.

## See Also


#### Reference
<a href="T_MailKit_Search_TextSearchQuery">TextSearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />