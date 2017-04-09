# SqlCertificateDatabase Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected SqlCertificateDatabase(
	DbConnection connection,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c790zwhc" target="_blank">System.Data.Common.DbConnection</a><br />The database <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password used for encrypting and decrypting the private keys.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*connection* is `null`.

-or-

*password* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase</a> using the provided database connection.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SqlCertificateDatabase">SqlCertificateDatabase Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />