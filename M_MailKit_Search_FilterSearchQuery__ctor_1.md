# FilterSearchQuery Constructor (String)
 

Initializes a new instance of the <a href="T_MailKit_Search_FilterSearchQuery">FilterSearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public FilterSearchQuery(
	string name
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the filter.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*name* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*name* is empty.</td></tr></table>

## Remarks
A search query that references a predefined filter.

## See Also


#### Reference
<a href="T_MailKit_Search_FilterSearchQuery">FilterSearchQuery Class</a><br /><a href="Overload_MailKit_Search_FilterSearchQuery__ctor">FilterSearchQuery Overload</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />