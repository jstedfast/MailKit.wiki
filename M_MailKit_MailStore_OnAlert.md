# MailStore.OnAlert Method 
 

Raise the alert event.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual void OnAlert(
	string message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The alert message.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*message* is `null`.</td></tr></table>

## Remarks
Raises the alert event.

## See Also


#### Reference
<a href="T_MailKit_MailStore">MailStore Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />