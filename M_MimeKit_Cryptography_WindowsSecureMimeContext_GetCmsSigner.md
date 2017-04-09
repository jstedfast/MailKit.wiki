# WindowsSecureMimeContext.GetCmsSigner Method 
 

Gets the cms signer for the specified <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.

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
Type: <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a><br />The cms signer.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a></td><td>A certificate for the specified *mailbox* could not be found.</td></tr></table>

## Remarks
Gets the cms signer for the specified <a href="T_MimeKit_MailboxAddress">MailboxAddress</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">WindowsSecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />