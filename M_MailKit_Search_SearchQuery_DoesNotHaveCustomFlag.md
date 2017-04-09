# SearchQuery.DoesNotHaveCustomFlag Method 
 

Match messages that do not have the specified custom flag set.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static TextSearchQuery DoesNotHaveCustomFlag(
	string flag
)
```


#### Parameters
&nbsp;<dl><dt>flag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The custom flag.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_TextSearchQuery">TextSearchQuery</a><br />A <a href="T_MailKit_Search_TextSearchQuery">TextSearchQuery</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*flag* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*flag* is empty.</td></tr></table>

## Remarks
Matches messages that do not have the specified custom flag set.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />