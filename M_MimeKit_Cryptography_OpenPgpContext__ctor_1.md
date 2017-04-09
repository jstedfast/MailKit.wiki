# OpenPgpContext Constructor (String, String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected OpenPgpContext(
	string pubring,
	string secring
)
```


#### Parameters
&nbsp;<dl><dt>pubring</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The public keyring file path.</dd><dt>secring</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The secret keyring file path.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*pubring* is `null`.

-or-

*secring* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An error occurred while reading one of the keyring files.</td></tr><tr><td>PgpException</td><td>An error occurred while parsing one of the keyring files.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext</a> using the specified public and private keyring paths.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext__ctor">OpenPgpContext Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />