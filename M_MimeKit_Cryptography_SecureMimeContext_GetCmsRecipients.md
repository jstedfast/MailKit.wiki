# SecureMimeContext.GetCmsRecipients Method 
 

Gets a collection of CmsRecipients for the specified mailboxes.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected CmsRecipientCollection GetCmsRecipients(
	IEnumerable<MailboxAddress> mailboxes
)
```


#### Parameters
&nbsp;<dl><dt>mailboxes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_MailboxAddress">MailboxAddress</a>)<br />The mailboxes.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_CmsRecipientCollection">CmsRecipientCollection</a><br />A <a href="T_MimeKit_Cryptography_CmsRecipientCollection">CmsRecipientCollection</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*mailboxes* is `null`.</td></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A certificate for one or more of the specified *mailboxes* could not be found.</td></tr></table>

## Remarks
Gets a collection of CmsRecipients for the specified mailboxes.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />