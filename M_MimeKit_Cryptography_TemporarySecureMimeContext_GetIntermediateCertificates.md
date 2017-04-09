# TemporarySecureMimeContext.GetIntermediateCertificates Method 
 

Gets the intermediate certificates.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override IX509Store GetIntermediateCertificates()
```


#### Return Value
Type: IX509Store<br />The intermediate certificates.

## Remarks
An intermediate certificate is any certificate that exists between the root certificate issued by a Certificate Authority (CA) and the certificate at the end of the chain.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_TemporarySecureMimeContext">TemporarySecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />