# SecureMimeDigitalSignature.Chain Property 
 

Gets the certificate chain.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public PkixCertPath Chain { get; }
```


#### Property Value
Type: PkixCertPath<br />The certificate chain.

## Remarks
If building the certificate chain failed, this value will be `null` and <a href="P_MimeKit_Cryptography_SecureMimeDigitalSignature_ChainException">ChainException</a> will be set.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeDigitalSignature">SecureMimeDigitalSignature Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />