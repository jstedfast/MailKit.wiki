# X509CertificateDatabase.Add Method (X509CertificateRecord)
 

Add the specified certificate record.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Add(
	X509CertificateRecord record
)
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_MimeKit_Cryptography_X509CertificateRecord">MimeKit.Cryptography.X509CertificateRecord</a><br />The certificate record.</dd></dl>

#### Implements
<a href="M_MimeKit_Cryptography_IX509CertificateDatabase_Add">IX509CertificateDatabase.Add(X509CertificateRecord)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*record* is `null`.</td></tr></table>

## Remarks
Adds the specified certificate record to the database.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateDatabase_Add">Add Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />