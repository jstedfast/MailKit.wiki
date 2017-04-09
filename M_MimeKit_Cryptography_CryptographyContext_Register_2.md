# CryptographyContext.Register Method (Type)
 

Registers a default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> or <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static void Register(
	Type type
)
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />A custom subclass of <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> or <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*type* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*type* is not a subclass of <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> or <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.

-or-

*type* does not have a parameterless constructor.</td></tr></table>

## Remarks
Registers the specified type as the default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> or <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="Overload_MimeKit_Cryptography_CryptographyContext_Register">Register Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />