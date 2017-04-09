# OpenPgpContext.GetPublicKey Method 
 

Gets the public key associated with the mailbox address.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected virtual PgpPublicKey GetPublicKey(
	MailboxAddress mailbox
)
```


#### Parameters
&nbsp;<dl><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The mailbox.</dd></dl>

#### Return Value
Type: PgpPublicKey<br />The encryption key.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*mailbox* is `null`.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PublicKeyNotFoundException">PublicKeyNotFoundException</a></td><td>The public key for the specified *mailbox* could not be found.</td></tr></table>

## Remarks
Gets the public key associated with the mailbox address.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />