# SqliteCertificateDatabase Constructor (String, String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public SqliteCertificateDatabase(
	string fileName,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file name.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password used for encrypting and decrypting the private keys.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*fileName* is `null`.

-or-

*password* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The specified file path is empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The user does not have access to read the specified file.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An error occurred reading the file.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase</a> and opens a connection to the SQLite database at the specified path using the Mono.Data.Sqlite binding to the native SQLite library.

If Mono.Data.Sqlite is not available or if an alternative binding to the native SQLite library is preferred, then consider using <a href="M_MimeKit_Cryptography_SqlCertificateDatabase__ctor">SqlCertificateDatabase(DbConnection, String)</a> instead.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_SqliteCertificateDatabase__ctor">SqliteCertificateDatabase Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />