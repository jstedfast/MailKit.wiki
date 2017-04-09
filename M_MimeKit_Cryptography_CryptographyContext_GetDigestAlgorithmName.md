# CryptographyContext.GetDigestAlgorithmName Method 
 

Gets the string name of the digest algorithm for use with the micalg parameter of a multipart/signed part.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract string GetDigestAlgorithmName(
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
Maps the <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> to the appropriate string identifier as used by the micalg parameter value of a multipart/signed Content-Type header.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />