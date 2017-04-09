# X509CrlRecordFields Enumeration
 

X.509 certificate revocation list record fields.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum X509CrlRecordFields
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CrlRecordFields.Id">**Id**</td><td>1</td><td>The "id" field is typically just the ROWID in the database.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CrlRecordFields.IsDelta">**IsDelta**</td><td>2</td><td>The "delta" field is a boolean value indicating whether the certificate revocation list is a delta.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CrlRecordFields.IssuerName">**IssuerName**</td><td>4</td><td>The "issuer name" field stores the issuer name of the certificate revocation list.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CrlRecordFields.ThisUpdate">**ThisUpdate**</td><td>8</td><td>The "this update" field stores the date and time of the most recent update.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CrlRecordFields.NextUpdate">**NextUpdate**</td><td>16</td><td>The "next update" field stores the date and time of the next scheduled update.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CrlRecordFields.Crl">**Crl**</td><td>32</td><td>The "crl" field stores the raw binary data of the certificate revocation list.</td></tr></table>

## Remarks
The record fields are used when querying the <a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase</a> for certificate revocation lists.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />