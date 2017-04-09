# OpenPgpContext.SignAndEncrypt Method (MailboxAddress, DigestAlgorithm, IEnumerable(MailboxAddress), Stream)
 

Cryptographically signs and encrypts the specified content for the specified recipients.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimePart SignAndEncrypt(
	MailboxAddress signer,
	DigestAlgorithm digestAlgo,
	IEnumerable<MailboxAddress> recipients,
	Stream content
)
```


#### Parameters
&nbsp;<dl><dt>signer</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The signer.</dd><dt>digestAlgo</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The digest algorithm to use for signing.</dd><dt>recipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The recipients.</dd><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimePart">MimePart</a><br />A new <a href="T_MimeKit_MimePart">MimePart</a> instance containing the encrypted data.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*signer* is `null`.

-or-

*recipients* is `null`.

-or-

*content* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*digestAlgo* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
One or more of the recipient keys cannot be used for encrypting.

-or-

No recipients were specified.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The specified <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> is not supported by this context.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PrivateKeyNotFoundException">PrivateKeyNotFoundException</a></td><td>The private key could not be found for *signer*.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PublicKeyNotFoundException">PublicKeyNotFoundException</a></td><td>A public key could not be found for one or more of the *recipients*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The user chose to cancel the password prompt.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>3 bad attempts were made to unlock the secret key.</td></tr></table>

## Remarks
Cryptographically signs and encrypts the specified content for the specified recipients.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_SignAndEncrypt">SignAndEncrypt Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />