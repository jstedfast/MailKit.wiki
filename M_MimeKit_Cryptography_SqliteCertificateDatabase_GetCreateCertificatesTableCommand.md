# SqliteCertificateDatabase.GetCreateCertificatesTableCommand Method 
 

Gets the command to create the certificates table.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override DbCommand GetCreateCertificatesTableCommand(
	DbConnection connection
)
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c790zwhc" target="_blank">System.Data.Common.DbConnection</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/c790zwhc" target="_blank">DbConnection</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/852d01k6" target="_blank">DbCommand</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/852d01k6" target="_blank">DbCommand</a>.

## Remarks
Constructs the command to create a certificates table suitable for storing <a href="T_MimeKit_Cryptography_X509CertificateRecord">X509CertificateRecord</a> objects.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SqliteCertificateDatabase">SqliteCertificateDatabase Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />