# FilterSearchQuery Constructor (MetadataTag)
 

Initializes a new instance of the <a href="T_MailKit_Search_FilterSearchQuery">FilterSearchQuery</a> class.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public FilterSearchQuery(
	MetadataTag filter
)
```


#### Parameters
&nbsp;<dl><dt>filter</dt><dd>Type: <a href="T_MailKit_MetadataTag">MailKit.MetadataTag</a><br />The metadata tag representing the filter.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*filter* does not reference a valid filter.</td></tr></table>

## Remarks
A search query that references a predefined filter.

## See Also


#### Reference
<a href="T_MailKit_Search_FilterSearchQuery">FilterSearchQuery Class</a><br /><a href="Overload_MailKit_Search_FilterSearchQuery__ctor">FilterSearchQuery Overload</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />