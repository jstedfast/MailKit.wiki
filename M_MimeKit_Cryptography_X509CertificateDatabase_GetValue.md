# X509CertificateDatabase.GetValue Method (X509CertificateRecord, String)
 

Gets the value for the specified column.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected Object GetValue(
	X509CertificateRecord record,
	string columnName
)
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecord">MimeKit.Cryptography.X509CertificateRecord</a><br />The certificate record.</dd><dt>columnName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The column name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*columnName* is not a known column name.</td></tr></table>

## Remarks
Gets the value for the specified column.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_GetValue">GetValue Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />