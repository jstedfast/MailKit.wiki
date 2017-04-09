# OpenPgpContext.Encrypt Method (EncryptionAlgorithm, IEnumerable(MailboxAddress), Stream)
 

Encrypts the specified content for the specified recipients.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimePart Encrypt(
	EncryptionAlgorithm algorithm,
	IEnumerable<MailboxAddress> recipients,
	Stream content
)
```


#### Parameters
&nbsp;<dl><dt>algorithm</dt><dd>Type: <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">MimeKit.Cryptography.EncryptionAlgorithm</a><br />The encryption algorithm.</dd><dt>recipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The recipients.</dd><dt>content</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimePart">MimePart</a><br />A new <a href="T_MimeKit_MimePart">MimePart</a> instance containing the encrypted data.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*recipients* is `null`.

-or-

*content* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
One or more of the recipient keys cannot be used for encrypting.

-or-

No recipients were specified.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PublicKeyNotFoundException">PublicKeyNotFoundException</a></td><td>A public key could not be found for one or more of the *recipients*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The specified encryption algorithm is not supported.</td></tr></table>

## Remarks
Encrypts the specified content for the specified recipients.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_Encrypt">Encrypt Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />