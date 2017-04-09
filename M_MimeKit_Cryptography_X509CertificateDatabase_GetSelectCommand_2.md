# X509CertificateDatabase.GetSelectCommand Method (IX509Selector, Boolean, Boolean, X509CertificateRecordFields)
 

Gets the database command to select certificate records matching the specified selector.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected abstract DbCommand GetSelectCommand(
	IX509Selector selector,
	bool trustedOnly,
	bool requirePrivateKey,
	X509CertificateRecordFields fields
)
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: IX509Selector<br />Selector.</dd><dt>trustedOnly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if only trusted certificates should be matched.</dd><dt>requirePrivateKey</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the certificate must have a private key.</dd><dt>fields</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecordFields">MimeKit.Cryptography.X509CertificateRecordFields</a><br />The fields to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/852d01k6" target="_blank">DbCommand</a><br />The database command.

## Remarks
Gets the database command to select certificate records matching the specified selector.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_GetSelectCommand">GetSelectCommand Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />