# DefaultSecureMimeContext Constructor (String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DefaultSecureMimeContext(
	string password
)
```


#### Parameters
&nbsp;<dl><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password used for encrypting and decrypting the private keys.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a></td><td>Mono.Data.Sqlite is not available.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The user does not have access to read the database at the default location.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An error occurred reading the database at the default location.</td></tr></table>

## Remarks

Allows the program to specify its own password for the default database.

Requires linking with Mono.Data.Sqlite.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_DefaultSecureMimeContext__ctor">DefaultSecureMimeContext Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />