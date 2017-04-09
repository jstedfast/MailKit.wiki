# X509CertificateDatabase.Find Method (IX509Selector, Boolean, X509CertificateRecordFields)
 

Finds the certificate records matching the specified selector.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<X509CertificateRecord> Find(
	IX509Selector selector,
	bool trustedOnly,
	X509CertificateRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: IX509Selector<br />The match selector or `null` to match all certificates.</dd><dt>trustedOnly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if only trusted certificates should be returned.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecordFields">MimeKit.Cryptography.X509CertificateRecordFields</a><br />The desired fields.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MimeKit_Cryptography_X509CertificateRecord">X509CertificateRecord</a>)<br />The matching certificate records populated with the desired fields.

#### Implements
<a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Find_2">IX509CertificateDatabase.Find(IX509Selector, Boolean, X509CertificateRecordFields)</a><br />

## Remarks
Searches the database for certificate records matching the selector, returning all of the matching records populated with the desired fields.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_Find">Find Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />