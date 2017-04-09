# DkimSigner Constructor (String, String, DkimSignatureAlgorithm)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected DkimSigner(
	string domain,
	string selector,
	DkimSignatureAlgorithm algorithm = DkimSignatureAlgorithm.RsaSha256
)
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The domain that the signer represents.</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The selector subdividing the domain.</dd><dt>algorithm (Optional)</dt><dd>Type: <a href="T_MimeKit_Cryptography_DkimSignatureAlgorithm">MimeKit.Cryptography.DkimSignatureAlgorithm</a><br />The signature algorithm.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*domain* is `null`.

-or-

*selector* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner Class</a><br /><a href="Overload_MimeKit_Cryptography_DkimSigner__ctor">DkimSigner Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />