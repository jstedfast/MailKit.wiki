# DefaultSecureMimeContext.GetCmsRecipient Method 
 

Gets the <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a> for the specified mailbox.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override CmsRecipient GetCmsRecipient(
	MailboxAddress mailbox
)
```


#### Parameters
&nbsp;<dl><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The mailbox.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a><br />A <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A certificate for the specified *mailbox* could not be found.</td></tr></table>

## Remarks

Constructs a <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a> with the appropriate certificate and <a href="P_MimeKit_Cryptography_CmsRecipient_EncryptionAlgorithms">EncryptionAlgorithms</a> for the specified mailbox.

If the mailbox is a <a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a>, the <a href="P_MimeKit_Cryptography_SecureMailboxAddress_Fingerprint">Fingerprint</a> property will be used instead of the mailbox address for database lookups.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />