# X509CertificateRecordFields Enumeration
 

X.509 certificate record fields.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum X509CertificateRecordFields
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CertificateRecordFields.Id">**Id**</td><td>1</td><td>The "id" field is typically just the ROWID in the database.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CertificateRecordFields.Trusted">**Trusted**</td><td>2</td><td>The "trusted" field is a boolean value indicating whether the certificate is trusted.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CertificateRecordFields.Algorithms">**Algorithms**</td><td>8</td><td>The "algorithms" field is used for storing the last known list of <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">EncryptionAlgorithm</a> values that are supported by the client associated with the certificate.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CertificateRecordFields.AlgorithmsUpdated">**AlgorithmsUpdated**</td><td>16</td><td>The "algorithms updated" field is used to store the timestamp of the most recent update to the Algorithms field.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CertificateRecordFields.Certificate">**Certificate**</td><td>32</td><td>The "certificate" field is sued for storing the binary data of the actual certificate.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509CertificateRecordFields.PrivateKey">**PrivateKey**</td><td>64</td><td>The "private key" field is used to store the encrypted binary data of the private key associated with the certificate, if available.</td></tr></table>

## Remarks
The record fields are used when querying the <a href="T_MimeKit_Cryptography_IX509CertificateDatabase">IX509CertificateDatabase</a> for certificates.

## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />