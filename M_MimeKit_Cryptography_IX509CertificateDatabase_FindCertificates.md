# IX509CertificateDatabase.FindCertificates Method 
 

Finds the certificates matching the specified selector.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
IEnumerable<X509Certificate> FindCertificates(
	IX509Selector selector
)
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: IX509Selector<br />The match selector or `null` to return all certificates.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(X509Certificate)<br />The matching certificates.

## Remarks
Searches the database for certificates matching the selector, returning all matching certificates.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase Interface</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />