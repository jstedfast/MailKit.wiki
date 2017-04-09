# OpenPgpContext.GetDigestAlgorithm Method (HashAlgorithmTag)
 

Gets the equivalent <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> for the specified HashAlgorithmTag.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static DigestAlgorithm GetDigestAlgorithm(
	HashAlgorithmTag hashAlgorithm
)
```


#### Parameters
&nbsp;<dl><dt>hashAlgorithm</dt><dd>Type: HashAlgorithmTag<br />The hash algorithm.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a><br />The digest algorithm.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*hashAlgorithm* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*hashAlgorithm* does not have an equivalent <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> value.</td></tr></table>

## Remarks
Gets the equivalent <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> for the specified HashAlgorithmTag.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_GetDigestAlgorithm">GetDigestAlgorithm Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />