# AccessRights Constructor (IEnumerable(AccessRight))
 

Initializes a new instance of the <a href="T_MailKit_AccessRights">AccessRights</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public AccessRights(
	IEnumerable<AccessRight> rights
)
```


#### Parameters
&nbsp;<dl><dt>rights</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_AccessRight">AccessRight</a>)<br />The access rights.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*rights* is `null`.</td></tr></table>

## Remarks
Creates a new set of access rights.

## See Also


#### Reference
<a href="T_MailKit_AccessRights">AccessRights Class</a><br /><a href="Overload_MailKit_AccessRights__ctor">AccessRights Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />