# SearchQuery.DoesNotHaveCustomFlags Method 
 

Match messages that do not have the specified custom flags set.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static SearchQuery DoesNotHaveCustomFlags(
	IEnumerable<string> flags
)
```


#### Parameters
&nbsp;<dl><dt>flags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The custom flags.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_SearchQuery">SearchQuery</a><br />A <a href="T_MailKit_Search_SearchQuery">SearchQuery</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*flags* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
One or more of the *flags* is `null` or empty.

-or-

No custom flags were given.</td></tr></table>

## Remarks
Matches messages that do not have the specified custom flags set.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />