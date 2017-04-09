# MultipartEncrypted.Create Method (OpenPgpContext, IEnumerable(MailboxAddress), MimeEntity)
 

**Note: This API is now obsolete.**

Create a multipart/encrypted MIME part by encrypting the specified entity.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use the equivalent Encrypt() method instead.")]
public static MultipartEncrypted Create(
	OpenPgpContext ctx,
	IEnumerable<MailboxAddress> recipients,
	MimeEntity entity
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_OpenPgpContext">MimeKit.Cryptography.OpenPgpContext</a><br />The OpenPGP cryptography context to use for encrypting.</dd><dt>recipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The recipients for the encrypted entity.</dd><dt>entity</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The entity to sign and encrypt.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted</a><br />A new <a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted</a> instance containing the encrypted version of the specified entity.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*ctx* is `null`.

-or-

*recipients* is `null`.

-or-

*entity* is `null`.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PublicKeyNotFoundException">PublicKeyNotFoundException</a></td><td>A public key for one or more of the *recipients* could not be found.</td></tr></table>

## Remarks
Encrypts the entity to the specified recipients, encapsulating the result in a new multipart/encrypted part.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted Class</a><br /><a href="Overload_MimeKit_Cryptography_MultipartEncrypted_Create">Create Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />