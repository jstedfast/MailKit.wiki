# SearchQuery.And Method (SearchQuery, SearchQuery)
 

Create a conditional AND operation.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static BinarySearchQuery And(
	SearchQuery left,
	SearchQuery right
)
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The first operand.</dd><dt>right</dt><dd>Type: <a href="T_MailKit_Search_SearchQuery">MailKit.Search.SearchQuery</a><br />The second operand.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_BinarySearchQuery">BinarySearchQuery</a><br />A <a href="T_MailKit_Search_BinarySearchQuery">BinarySearchQuery</a> representing the conditional AND operation.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*left* is `null`.

-or-

*right* is `null`.</td></tr></table>

## Remarks
A conditional AND operation only evaluates the second operand if the first operand evaluates to true.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="Overload_MailKit_Search_SearchQuery_And">And Overload</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />