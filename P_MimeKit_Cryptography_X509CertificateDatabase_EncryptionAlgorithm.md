# X509CertificateDatabase.EncryptionAlgorithm Property 
 

Gets or sets the algorithm used for encrypting the private keys.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected DerObjectIdentifier EncryptionAlgorithm { get; set; }
```


#### Property Value
Type: DerObjectIdentifier<br />The encryption algorithm.

## Remarks

The encryption algorithm should be one of the PBE (password-based encryption) algorithms supported by Bouncy Castle.

The default algorithm is SHA-256 + AES256.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />