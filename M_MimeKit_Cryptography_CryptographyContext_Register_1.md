# CryptographyContext.Register Method (Func(SecureMimeContext))
 

Registers a default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> factory.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static void Register(
	Func<SecureMimeContext> factory
)
```


#### Parameters
&nbsp;<dl><dt>factory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>)<br />A factory that creates a new instance of <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*factory* is `null`.</td></tr></table>

## Remarks
Registers a factory that will return a new instance of the default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="Overload_MimeKit_Cryptography_CryptographyContext_Register">Register Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />