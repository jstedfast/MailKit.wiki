# X509CrlRecord Constructor (X509Crl)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_X509CrlRecord">X509CrlRecord</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public X509CrlRecord(
	X509Crl crl
)
```


#### Parameters
&nbsp;<dl><dt>crl</dt><dd>Type: X509Crl<br />The certificate revocation list.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*crl* is `null`.</td></tr></table>

## Remarks
Creates a new CRL record for storing in a <a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CrlRecord">X509CrlRecord Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CrlRecord__ctor">X509CrlRecord Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />