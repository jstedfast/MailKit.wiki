# OrderBy Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Search_OrderBy">OrderBy</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public OrderBy(
	OrderByType type,
	SortOrder order
)
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_MailKit_Search_OrderByType">MailKit.Search.OrderByType</a><br />The field to sort by.</dd><dt>order</dt><dd>Type: <a href="T_MailKit_Search_SortOrder">MailKit.Search.SortOrder</a><br />The sort order.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*order* cannot be <a href="T_MailKit_Search_SortOrder">None</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_Search_OrderBy">OrderBy Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />