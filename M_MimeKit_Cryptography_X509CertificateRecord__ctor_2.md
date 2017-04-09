# X509CertificateRecord Constructor (X509Certificate, AsymmetricKeyParameter)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_X509CertificateRecord">X509CertificateRecord</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public X509CertificateRecord(
	X509Certificate certificate,
	AsymmetricKeyParameter key
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The certificate.</dd><dt>key</dt><dd>Type: AsymmetricKeyParameter<br />The private key.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*certificate* is `null`.

-or-

*key* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*key* is not a private key.</td></tr></table>

## Remarks
Creates a new certificate record with a private key for storing in a <a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateRecord">X509CertificateRecord Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateRecord__ctor">X509CertificateRecord Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />