# AccessControlList Constructor (IEnumerable(AccessControl))
 

Initializes a new instance of the <a href="T_MailKit_AccessControlList">AccessControlList</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public AccessControlList(
	IEnumerable<AccessControl> controls
)
```


#### Parameters
&nbsp;<dl><dt>controls</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_AccessControl">AccessControl</a>)<br />The list of access controls.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*controls* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_AccessControlList">AccessControlList</a>.

## See Also


#### Reference
<a href="T_MailKit_AccessControlList">AccessControlList Class</a><br /><a href="Overload_MailKit_AccessControlList__ctor">AccessControlList Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />