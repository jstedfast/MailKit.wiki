# AccessControl Constructor (String, String)
 

Initializes a new instance of the <a href="T_MailKit_AccessControl">AccessControl</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public AccessControl(
	string name,
	string rights
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The identifier name.</dd><dt>rights</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The access rights.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*name* is `null`.

-or-

*rights* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_AccessControl">AccessControl</a> with the given name and access rights.

## See Also


#### Reference
<a href="T_MailKit_AccessControl">AccessControl Class</a><br /><a href="Overload_MailKit_AccessControl__ctor">AccessControl Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />