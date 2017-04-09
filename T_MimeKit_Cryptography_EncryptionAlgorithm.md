# EncryptionAlgorithm Enumeration
 

Encryption algorithms supported by S/MIME and OpenPGP.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum EncryptionAlgorithm
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Aes128">**Aes128**</td><td>0</td><td>The AES 128-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Aes192">**Aes192**</td><td>1</td><td>The AES 192-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Aes256">**Aes256**</td><td>2</td><td>The AES 256-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Camellia128">**Camellia128**</td><td>3</td><td>The Camellia 128-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Camellia192">**Camellia192**</td><td>4</td><td>The Camellia 192-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Camellia256">**Camellia256**</td><td>5</td><td>The Camellia 256-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Cast5">**Cast5**</td><td>6</td><td>The Cast-5 128-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Des">**Des**</td><td>7</td><td>The DES 56-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.TripleDes">**TripleDes**</td><td>8</td><td>The Triple-DES encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Idea">**Idea**</td><td>9</td><td>The IDEA 128-bit encryption algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Blowfish">**Blowfish**</td><td>10</td><td>The blowfish encryption algorithm (OpenPGP only).</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.Twofish">**Twofish**</td><td>11</td><td>The twofish encryption algorithm (OpenPGP only).</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.RC240">**RC240**</td><td>12</td><td>The RC2 40-bit encryption algorithm (S/MIME only).</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.RC264">**RC264**</td><td>13</td><td>The RC2 64-bit encryption algorithm (S/MIME only).</td></tr><tr><td /><td target="F:MimeKit.Cryptography.EncryptionAlgorithm.RC2128">**RC2128**</td><td>14</td><td>The RC2 128-bit encryption algorithm (S/MIME only).</td></tr></table>

## Remarks

Represents the available encryption algorithms for use with S/MIME and OpenPGP.

RC-2/40 was required by all S/MIME v2 implementations. However, since the mid-to-late 1990's, RC-2/40 has been considered to be extremely weak and starting with S/MIME v3.0 (published in 1999), all S/MIME implementations are required to implement support for Triple-DES (aka 3DES) and should no longer encrypt using RC-2/40 unless explicitly requested to do so by the user.

These days, most S/MIME implementations support the AES-128 and AES-256 algorithms which are the recommended algorithms specified in S/MIME v3.2 and should be preferred over the use of Triple-DES unless the client capabilities of one or more of the recipients is unknown (or only supports Triple-DES).


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />