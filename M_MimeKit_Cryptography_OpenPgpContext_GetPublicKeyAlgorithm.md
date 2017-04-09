# OpenPgpContext.GetPublicKeyAlgorithm Method 
 

Gets the equivalent <a href="T_MimeKit_Cryptography_PublicKeyAlgorithm">PublicKeyAlgorithm</a> for the specified PublicKeyAlgorithmTag.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static PublicKeyAlgorithm GetPublicKeyAlgorithm(
	PublicKeyAlgorithmTag algorithm
)
```


#### Parameters
&nbsp;<dl><dt>algorithm</dt><dd>Type: PublicKeyAlgorithmTag<br />The public-key algorithm.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_PublicKeyAlgorithm">PublicKeyAlgorithm</a><br />The public-key algorithm.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*algorithm* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*algorithm* does not have an equivalent <a href="T_MimeKit_Cryptography_PublicKeyAlgorithm">PublicKeyAlgorithm</a> value.</td></tr></table>

## Remarks
Gets the equivalent <a href="T_MimeKit_Cryptography_PublicKeyAlgorithm">PublicKeyAlgorithm</a> for the specified PublicKeyAlgorithmTag.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />