# CmsSigner Constructor (Stream, String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public CmsSigner(
	Stream stream,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The raw certificate and key data in pkcs12 format.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password to unlock the stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*stream* is `null`.

-or-

*password* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*stream* does not contain a private key.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a>, loading the X.509 certificate and private key from the specified stream.

The initial value of the <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> will be set to <a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha1</a> and both the <a href="P_MimeKit_Cryptography_CmsSigner_SignedAttributes">SignedAttributes</a> and <a href="P_MimeKit_Cryptography_CmsSigner_UnsignedAttributes">UnsignedAttributes</a> properties will be initialized to empty tables.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner Class</a><br /><a href="Overload_MimeKit_Cryptography_CmsSigner__ctor">CmsSigner Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />