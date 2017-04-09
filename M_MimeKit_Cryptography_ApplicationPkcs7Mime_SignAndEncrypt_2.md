# ApplicationPkcs7Mime.SignAndEncrypt Method (SecureMimeContext, MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), MimeEntity)
 

Cryptographically signs and encrypts the specified entity.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static ApplicationPkcs7Mime SignAndEncrypt(
	SecureMimeContext ctx,
	MailboxAddress signer,
	DigestAlgorithm digestAlgo,
	IEnumerable<MailboxAddress> recipients,
	MimeEntity entity
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_SecureMimeContext">MimeKit.Cryptography.SecureMimeContext</a><br />The S/MIME context to use for signing and encrypting.</dd><dt>signer</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The signer.</dd><dt>digestAlgo</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The digest algorithm to use for signing.</dd><dt>recipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The recipients.</dd><dt>entity</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The entity.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a><br />The signed and encrypted entity.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*ctx* is `null`.

-or-

*signer* is `null`.

-or-

*recipients* is `null`.

-or-

*entity* is `null`.</td></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>
A signing certificate could not be found for *signer*.

-or-

A certificate could not be found for one or more of the *recipients*.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Cryptographically signs entity using the supplied signer and then encrypts the result to the specified recipients.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_SignAndEncrypt">SignAndEncrypt Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />