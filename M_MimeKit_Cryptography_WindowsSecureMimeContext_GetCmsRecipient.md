# WindowsSecureMimeContext.GetCmsRecipient Method 
 

Gets the X.509 certificate associated with the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.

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
Type: <a href="T_MimeKit_Cryptography_CmsRecipient">CmsRecipient</a><br />The certificate.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A certificate for the specified *mailbox* could not be found.</td></tr></table>

## Remarks
Gets the X.509 certificate associated with the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">WindowsSecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />