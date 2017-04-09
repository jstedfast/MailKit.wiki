# ApplicationPkcs7Mime.Sign Method (SecureMimeContext, MailboxAddress, DigestAlgorithm, MimeEntity)
 

Cryptographically signs the specified entity.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static ApplicationPkcs7Mime Sign(
	SecureMimeContext ctx,
	MailboxAddress signer,
	DigestAlgorithm digestAlgo,
	MimeEntity entity
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_SecureMimeContext">MimeKit.Cryptography.SecureMimeContext</a><br />The S/MIME context to use for signing.</dd><dt>signer</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The signer.</dd><dt>digestAlgo</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The digest algorithm to use for signing.</dd><dt>entity</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The entity.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a><br />The signed entity.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*ctx* is `null`.

-or-

*signer* is `null`.

-or-

*entity* is `null`.</td></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A signing certificate could not be found for *signer*.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks

Signs the entity using the supplied signer, digest algorithm and <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.

For better interoperability with other mail clients, you should use <a href="M_MimeKit_Cryptography_MultipartSigned_Create_3">Create(SecureMimeContext, CmsSigner, MimeEntity)</a> instead as the multipart/signed format is supported among a much larger subset of mail client software.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_Sign">Sign Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />