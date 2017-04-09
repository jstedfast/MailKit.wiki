# X509KeyUsageFlags Enumeration
 

X.509 key usage flags.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum X509KeyUsageFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.None">**None**</td><td>0</td><td>No limitations for the key usage are set.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.EncipherOnly">**EncipherOnly**</td><td>1</td><td>The key may only be used for enciphering data during key agreement.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.CrlSign">**CrlSign**</td><td>2</td><td>The key may be used for verifying signatures on certificate revocation lists (CRLs).</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.KeyCertSign">**KeyCertSign**</td><td>4</td><td>The key may be used for verifying signatures on certificates.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.KeyAgreement">**KeyAgreement**</td><td>8</td><td>The key is meant to be used for key agreement.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.DataEncipherment">**DataEncipherment**</td><td>16</td><td>The key may be used for data encipherment.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.KeyEncipherment">**KeyEncipherment**</td><td>32</td><td>The key is meant to be used for key encipherment.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.NonRepudiation">**NonRepudiation**</td><td>64</td><td>The key may be used to verify digital signatures used to provide a non-repudiation service.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.DigitalSignature">**DigitalSignature**</td><td>128</td><td>The key may be used for digitally signing data.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.X509KeyUsageFlags.DecipherOnly">**DecipherOnly**</td><td>32768</td><td>The key may only be used for deciphering data during key agreement.</td></tr></table>

## Remarks

The X.509 Key Usage Flags can be used to determine what operations a certificate can be used for.

A value of None indicates that there are no restrictions on the use of the X509Certificate.


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />