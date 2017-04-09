# OpenPgpContext.GetPrivateKey Method (Int64)
 

Gets the private key.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected PgpPrivateKey GetPrivateKey(
	long keyId
)
```


#### Parameters
&nbsp;<dl><dt>keyId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The key identifier.</dd></dl>

#### Return Value
Type: PgpPrivateKey<br />The private key.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>The specified secret key could not be found.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The user chose to cancel the password prompt.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>3 bad attempts were made to unlock the secret key.</td></tr></table>

## Remarks
Gets the private key.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_GetPrivateKey">GetPrivateKey Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />