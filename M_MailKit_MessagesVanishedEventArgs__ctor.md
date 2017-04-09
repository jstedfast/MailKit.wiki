# MessagesVanishedEventArgs Constructor 
 

Initializes a new instance of the <a href="T_MailKit_MessagesVanishedEventArgs">MessagesVanishedEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public MessagesVanishedEventArgs(
	IList<UniqueId> uids,
	bool earlier
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The list of unique identifiers.</dd><dt>earlier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, the messages vanished in the past as opposed to just now.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uids* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_MessagesVanishedEventArgs">MessagesVanishedEventArgs</a>.

## See Also


#### Reference
<a href="T_MailKit_MessagesVanishedEventArgs">MessagesVanishedEventArgs Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />