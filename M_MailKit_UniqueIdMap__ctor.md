# UniqueIdMap Constructor 
 

Initializes a new instance of the <a href="T_MailKit_UniqueIdMap">UniqueIdMap</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UniqueIdMap(
	IList<UniqueId> source,
	IList<UniqueId> destination
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The unique identifiers used in the source folder.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The unique identifiers used in the destination folder.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*source* is `null`.

-or-

*destination* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_UniqueIdMap">UniqueIdMap</a>.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdMap">UniqueIdMap Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />