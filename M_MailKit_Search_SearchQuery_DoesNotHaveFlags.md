# SearchQuery.DoesNotHaveFlags Method 
 

Match messages that do not have the specified flags set.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static SearchQuery DoesNotHaveFlags(
	MessageFlags flags
)
```


#### Parameters
&nbsp;<dl><dt>flags</dt><dd>Type: <a href="T_MailKit_MessageFlags">MailKit.MessageFlags</a><br />The message flags.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_SearchQuery">SearchQuery</a><br />A <a href="T_MailKit_Search_SearchQuery">SearchQuery</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*flags* does not contain any of the valie flag values.</td></tr></table>

## Remarks
Matches messages that do not have the specified flags set.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />