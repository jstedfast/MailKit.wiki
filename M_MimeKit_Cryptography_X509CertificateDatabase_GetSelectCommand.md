# X509CertificateDatabase.GetSelectCommand Method (MailboxAddress, DateTime, Boolean, X509CertificateRecordFields)
 

Gets the database command to select the certificate records for the specified mailbox.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected abstract DbCommand GetSelectCommand(
	MailboxAddress mailbox,
	DateTime now,
	bool requirePrivateKey,
	X509CertificateRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>mailbox</dt><dd>Type: <a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />The mailbox.</dd><dt>now</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The date and time for which the certificate should be valid.</dd><dt>requirePrivateKey</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the certificate must have a private key.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecordFields">MimeKit.Cryptography.X509CertificateRecordFields</a><br />The fields to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/852d01k6" target="_blank">DbCommand</a><br />The database command.

## Remarks
Gets the database command to select the certificate records for the specified mailbox.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand">GetSelectCommand Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />