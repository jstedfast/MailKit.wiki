# OpenPgpContext.GetDigestAlgorithmName Method 
 

Gets the string name of the digest algorithm for use with the micalg parameter of a multipart/signed part.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override string GetDigestAlgorithmName(
	DigestAlgorithm micalg
)
```


#### Parameters
&nbsp;<dl><dt>micalg</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The digest algorithm.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The micalg value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*micalg* is out of range.</td></tr></table>

## Remarks

Maps the <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> to the appropriate string identifier as used by the micalg parameter value of a multipart/signed Content-Type header. For example:
&nbsp;<table><tr><th>Algorithm</th><th>Name</th></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">MD5</a></td><td>pgp-md5</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha1</a></td><td>pgp-sha1</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">RipeMD160</a></td><td>pgp-ripemd160</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">MD2</a></td><td>pgp-md2</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Tiger192</a></td><td>pgp-tiger192</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Haval5160</a></td><td>pgp-haval-5-160</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha256</a></td><td>pgp-sha256</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha384</a></td><td>pgp-sha384</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha512</a></td><td>pgp-sha512</td></tr><tr><td><a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha224</a></td><td>pgp-sha224</td></tr></table>

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />