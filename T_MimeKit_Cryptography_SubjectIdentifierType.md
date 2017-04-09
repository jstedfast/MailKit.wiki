# SubjectIdentifierType Enumeration
 

The method to use for identifying a certificate.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum SubjectIdentifierType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.SubjectIdentifierType.Unknown">**Unknown**</td><td>0</td><td>The identifier type is unknown.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.SubjectIdentifierType.IssuerAndSerialNumber">**IssuerAndSerialNumber**</td><td>1</td><td>Identify the certificate by its Issuer and Serial Number properties.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.SubjectIdentifierType.SubjectKeyIdentifier">**SubjectKeyIdentifier**</td><td>2</td><td>Identify the certificate by the sha1 hash of its public key.</td></tr></table>

## Remarks
The method to use for identifying a certificate.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />