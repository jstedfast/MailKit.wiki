# OpenPgpContext.GetHashAlgorithm Method 
 

Gets the equivalent HashAlgorithmTag for the specified <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static HashAlgorithmTag GetHashAlgorithm(
	DigestAlgorithm digestAlgo
)
```


#### Parameters
&nbsp;<dl><dt>digestAlgo</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The digest algorithm.</dd></dl>

#### Return Value
Type: HashAlgorithmTag<br />The hash algorithm.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*digestAlgo* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*digestAlgo* is not a supported digest algorithm.</td></tr></table>

## Remarks
Maps a <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> to the equivalent HashAlgorithmTag.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />