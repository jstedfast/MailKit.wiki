# X509CertificateDatabase.Find Method (X509Name, X509CrlRecordFields)
 

Finds the CRL records for the specified issuer.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<X509CrlRecord> Find(
	X509Name issuer,
	X509CrlRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>issuer</dt><dd>Type: X509Name<br />The issuer.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CrlRecordFields">MimeKit.Cryptography.X509CrlRecordFields</a><br />The desired fields.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_Cryptography_X509CrlRecord">X509CrlRecord</a>)<br />The matching CRL records populated with the desired fields.

#### Implements
<a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_1">IX509CertificateDatabase.Find(X509Name, X509CrlRecordFields)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*issuer* is `null`.</td></tr></table>

## Remarks
Searches the database for CRL records matching the specified issuer, returning all matching records populated with the desired fields.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_Find">Find Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />