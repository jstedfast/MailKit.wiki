# MimeMessage Constructor (Object[])
 

Initializes a new instance of the <a href="T_MimeKit_MimeMessage">MimeMessage</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeMessage(
	params Object[] args
)
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />An array of initialization parameters: headers and message parts.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*args* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*args* contains more than one <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

-or-

*args* contains one or more arguments of an unknown type.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_MimeMessage">MimeMessage</a>.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="Overload_MimeKit_MimeMessage__ctor">MimeMessage Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />