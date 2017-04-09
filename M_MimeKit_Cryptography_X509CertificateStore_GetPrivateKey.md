# X509CertificateStore.GetPrivateKey Method 
 

Gets the private key for the specified certificate.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public AsymmetricKeyParameter GetPrivateKey(
	X509Certificate certificate
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The certificate.</dd></dl>

#### Return Value
Type: AsymmetricKeyParameter<br />The private key on success; otherwise `null`.

## Remarks
Gets the private key for the specified certificate, if it exists.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateStore">X509CertificateStore Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />