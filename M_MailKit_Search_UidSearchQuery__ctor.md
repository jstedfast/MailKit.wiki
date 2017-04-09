# UidSearchQuery Constructor (UniqueId)
 

Initializes a new instance of the <a href="T_MailKit_Search_UidSearchQuery">UidSearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UidSearchQuery(
	UniqueId uid
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier to match against.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*uid* is an invalid unique identifier.</td></tr></table>

## Remarks
Creates a new unique identifier-based search query.

## See Also


#### Reference
<a href="T_MailKit_Search_UidSearchQuery">UidSearchQuery Class</a><br /><a href="Overload_MailKit_Search_UidSearchQuery__ctor">UidSearchQuery Overload</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />