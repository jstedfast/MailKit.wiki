# UnarySearchQuery Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Search_UnarySearchQuery">UnarySearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UnarySearchQuery(
	SearchTerm term,
	SearchQuery operand
)
```


#### Parameters
&nbsp;<dl><dt>term</dt><dd>Type: <a href="T_MailKit_Search_SearchTerm">MailKit.Search.SearchTerm</a><br />The search term.</dd><dt>operand</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The operand.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*operand* is `null`.</td></tr></table>

## Remarks
Creates a new unary search query.

## See Also


#### Reference
<a href="T_MailKit_Search_UnarySearchQuery">UnarySearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />