# DigestAlgorithm Enumeration
 

A digest algorithm.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum DigestAlgorithm
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.None">**None**</td><td>0</td><td>No digest algorithm specified.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.MD5">**MD5**</td><td>1</td><td>The MD5 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Sha1">**Sha1**</td><td>2</td><td>The SHA-1 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.RipeMD160">**RipeMD160**</td><td>3</td><td>The Ripe-MD/160 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.DoubleSha">**DoubleSha**</td><td>4</td><td>The double-SHA digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.MD2">**MD2**</td><td>5</td><td>The MD2 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Tiger192">**Tiger192**</td><td>6</td><td>The TIGER/192 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Haval5160">**Haval5160**</td><td>7</td><td>The HAVAL 5-pass 160-bit digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Sha256">**Sha256**</td><td>8</td><td>The SHA-256 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Sha384">**Sha384**</td><td>9</td><td>The SHA-384 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Sha512">**Sha512**</td><td>10</td><td>The SHA-512 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.Sha224">**Sha224**</td><td>11</td><td>The SHA-224 digest algorithm.</td></tr><tr><td /><td target="F:MimeKit.Cryptography.DigestAlgorithm.MD4">**MD4**</td><td>301</td><td>The MD4 digest algorithm.</td></tr></table>

## Remarks

Digest algorithms are secure hashing algorithms that are used to generate unique fixed-length signatures for arbitrary data.

The most commonly used digest algorithms are currently MD5 and SHA-1, however, MD5 was successfully broken in 2008 and should be avoided. In late 2013, Microsoft announced that they would be retiring their use of SHA-1 in their products by 2016 with the assumption that its days as an unbroken digest algorithm were numbered. It is speculated that the SHA-1 digest algorithm will be vulnerable to collisions, and thus no longer considered secure, by 2018.

Microsoft and other vendors plan to move to the SHA-2 suite of digest algorithms which includes the following 4 variants: SHA-224, SHA-256, SHA-384, and SHA-512.


## See Also


#### Reference
<a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />