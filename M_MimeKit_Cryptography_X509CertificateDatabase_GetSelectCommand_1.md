# X509CertificateDatabase.GetSelectCommand Method (X509Name, X509CrlRecordFields)
 

Gets the database command to select the CRL records matching the specified issuer.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected abstract DbCommand GetSelectCommand(
	X509Name issuer,
	X509CrlRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>issuer</dt><dd>Type: X509Name<br />The issuer.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CrlRecordFields">MimeKit.Cryptography.X509CrlRecordFields</a><br />The fields to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/852d01k6" target="_blank">DbCommand</a><br />The database command.

## Remarks
Gets the database command to select the CRL records matching the specified issuer.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand">GetSelectCommand Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />