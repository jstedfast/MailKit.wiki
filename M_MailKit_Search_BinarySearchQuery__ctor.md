# BinarySearchQuery Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Search_BinarySearchQuery">BinarySearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public BinarySearchQuery(
	SearchTerm term,
	SearchQuery left,
	SearchQuery right
)
```


#### Parameters
&nbsp;<dl><dt>term</dt><dd>Type: <a href="T_MailKit_Search_SearchTerm">MailKit.Search.SearchTerm</a><br />THe search term.</dd><dt>left</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The left expression.</dd><dt>right</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The right expression.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*left* is `null`.

-or-

*right* is `null`.</td></tr></table>

## Remarks
Creates a new binary search query.

## See Also


#### Reference
<a href="T_MailKit_Search_BinarySearchQuery">BinarySearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />