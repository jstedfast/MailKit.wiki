# X509CertificateDatabase.GetUpdateCommand Method (X509CertificateRecord, X509CertificateRecordFields)
 

Gets the database command to update the specified record.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected abstract DbCommand GetUpdateCommand(
	X509CertificateRecord record,
	X509CertificateRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecord">MimeKit.Cryptography.X509CertificateRecord</a><br />The certificate record.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecordFields">MimeKit.Cryptography.X509CertificateRecordFields</a><br />The fields to update.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/852d01k6" target="_blank">DbCommand</a><br />The database command.

## Remarks
Gets the database command to update the specified record.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_GetUpdateCommand">GetUpdateCommand Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />