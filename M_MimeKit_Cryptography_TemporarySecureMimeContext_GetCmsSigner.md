# TemporarySecureMimeContext.GetCmsSigner Method 
 

Gets the <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a> for the specified mailbox.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override CmsSigner GetCmsSigner(
	MailboxAddress mailbox,
	DigestAlgorithm digestAlgo
)
```


#### Parameters
&nbsp;<dl><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The mailbox.</dd><dt>digestAlgo</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigestAlgorithm">MimeKit.Cryptography.DigestAlgorithm</a><br />The preferred digest algorithm.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a><br />A <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A certificate for the specified *mailbox* could not be found.</td></tr></table>

## Remarks

Constructs a <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a> with the appropriate signing certificate for the specified mailbox.

If the mailbox is a <a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a>, the <a href="P_MimeKit_Cryptography_SecureMailboxAddress_Fingerprint">Fingerprint</a> property will be used instead of the mailbox address for database lookups.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_TemporarySecureMimeContext">TemporarySecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />