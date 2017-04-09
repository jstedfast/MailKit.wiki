# HeaderSearchQuery Constructor 
 

Initializes a new instance of the <a href="T_MailKit_Search_HeaderSearchQuery">HeaderSearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public HeaderSearchQuery(
	string field,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The header field name.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The value to match against.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*field* is `null`.

-or-

*value* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*field* is empty.</td></tr></table>

## Remarks
Creates a new header search query.

## See Also


#### Reference
<a href="T_MailKit_Search_HeaderSearchQuery">HeaderSearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />