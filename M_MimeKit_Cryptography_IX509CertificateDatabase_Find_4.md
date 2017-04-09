# IX509CertificateDatabase.Find Method (X509Crl, X509CrlRecordFields)
 

Finds the specified certificate revocation list.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
X509CrlRecord Find(
	X509Crl crl,
	X509CrlRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>crl</dt><dd>Type: X509Crl<br />The certificate revocation list.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CrlRecordFields">MimeKit.Cryptography.X509CrlRecordFields</a><br />The desired fields.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_X509CrlRecord">X509CrlRecord</a><br />The matching record if found; otherwise `null`.

## Remarks
Searches the database for the specified CRL, returning the matching record with the desired fields populated.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase Interface</a><br /><a href="Overload_MimeKit_Cryptography_IX509CertificateDatabase_Find">Find Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />