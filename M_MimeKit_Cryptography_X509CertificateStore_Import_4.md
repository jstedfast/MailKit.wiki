# X509CertificateStore.Import Method (String)
 

Imports the certificate(s) from the specified file.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Import(
	string fileName
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the file to import.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*fileName* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>The specified file could not be found.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An error occurred reading the file.</td></tr></table>

## Remarks
Imports the certificate(s) from the specified file.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateStore">X509CertificateStore Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateStore_Import">Import Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />