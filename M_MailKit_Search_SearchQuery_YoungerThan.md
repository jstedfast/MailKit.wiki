# SearchQuery.YoungerThan Method 
 

Match messages younger than the specified number of seconds.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static NumericSearchQuery YoungerThan(
	int seconds
)
```


#### Parameters
&nbsp;<dl><dt>seconds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of seconds.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_NumericSearchQuery">NumericSearchQuery</a><br />A <a href="T_MailKit_Search_NumericSearchQuery">NumericSearchQuery</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The number of seconds cannot be less than `1`.</td></tr></table>

## Remarks
Matches messages younger than the specified number of seconds.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />