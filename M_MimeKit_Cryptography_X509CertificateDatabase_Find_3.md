# X509CertificateDatabase.Find Method (X509Certificate, X509CertificateRecordFields)
 

Find the specified certificate.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public X509CertificateRecord Find(
	X509Certificate certificate,
	X509CertificateRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The certificate.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecordFields">MimeKit.Cryptography.X509CertificateRecordFields</a><br />The desired fields.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_X509CertificateRecord">X509CertificateRecord</a><br />The matching record if found; otherwise `null`.

#### Implements
<a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_3">IX509CertificateDatabase.Find(X509Certificate, X509CertificateRecordFields)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*certificate* is `null`.</td></tr></table>

## Remarks
Searches the database for the specified certificate, returning the matching record with the desired fields populated.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_Find">Find Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />