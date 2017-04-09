# WindowsSecureMimeContext.EncapsulatedSign Method (MailboxAddress, DigestAlgorithm, Stream)
 

Sign and encapsulate the content using the specified signer.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override ApplicationPkcs7Mime EncapsulatedSign(
	MailboxAddress signer,
	DigestAlgorithm digestAlgo,
	Stream content
)
```


#### Parameters
&nbsp;<dl><dt>signer</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The signer.</dd><dt>digestAlgo</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The digest algorithm to use for signing.</dd><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a><br />A new <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a> instance containing the detached signature data.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*signer* is `null`.

-or-

*content* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*digestAlgo* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The specified <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> is not supported by this context.</td></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A signing certificate could not be found for *signer*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/30ey6wfx" target="_blank">CryptographicException</a></td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Sign and encapsulate the content using the specified signer.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">WindowsSecureMimeContext Class</a><br /><a href="Overload_MimeKit_Cryptography_WindowsSecureMimeContext_EncapsulatedSign">EncapsulatedSign Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />