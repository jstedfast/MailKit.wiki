# DkimSigner Constructor (Stream, String, String, DkimSignatureAlgorithm)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DkimSigner(
	Stream stream,
	string domain,
	string selector,
	DkimSignatureAlgorithm algorithm = DkimSignatureAlgorithm.RsaSha256
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream containing the private key.</dd><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The domain that the signer represents.</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The selector subdividing the domain.</dd><dt>algorithm (Optional)</dt><dd>Type: <a href="T_MimeKit_Cryptography_DkimSignatureAlgorithm">MimeKit.Cryptography.DkimSignatureAlgorithm</a><br />The signature algorithm.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*stream* is `null`.

-or-

*domain* is `null`.

-or-

*selector* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>The file did not contain a private key.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DkimSigner">DkimSigner Class</a><br /><a href="Overload_MimeKit_Cryptography_DkimSigner__ctor">DkimSigner Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />