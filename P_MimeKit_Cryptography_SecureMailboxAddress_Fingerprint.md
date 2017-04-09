# SecureMailboxAddress.Fingerprint Property 
 

Gets the fingerprint of the certificate and/or key to use for signing or encrypting. 

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string Fingerprint { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The fingerprint of the certificate.

## Remarks
A fingerprint is a SHA-1 hash of the raw certificate data and is often used as a unique identifier for a particular certificate in a certificate store.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms148466" target="_blank">X509Certificate2.Thumbprint</a><br /><a href="T_MimeKit_Cryptography_X509CertificateExtensions">MimeKit.Cryptography.X509CertificateExtensions</a><br />