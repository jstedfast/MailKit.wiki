# CmsSigner Constructor (X509Certificate, AsymmetricKeyParameter)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public CmsSigner(
	X509Certificate certificate,
	AsymmetricKeyParameter key
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The signer's certificate.</dd><dt>key</dt><dd>Type: AsymmetricKeyParameter<br />The signer's private key.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*certificate* is `null`.

-or-

*key* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*certificate* cannot be used for signing.

-or-

*key* is not a private key.</td></tr></table>

## Remarks

The initial value of the <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> will be set to <a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha1</a> and both the <a href="P_MimeKit_Cryptography_CmsSigner_SignedAttributes">SignedAttributes</a> and <a href="P_MimeKit_Cryptography_CmsSigner_UnsignedAttributes">UnsignedAttributes</a> properties will be initialized to empty tables.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner Class</a><br /><a href="Overload_MimeKit_Cryptography_CmsSigner__ctor">CmsSigner Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />