# X509CertificateStore.Import Method (Byte[])
 

Imports the certificate(s) from the specified byte array.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Import(
	byte[] rawData
)
```


#### Parameters
&nbsp;<dl><dt>rawData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The raw certificate data.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*rawData* is `null`.</td></tr></table>

## Remarks
Imports the certificate(s) from the specified byte array.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateStore">X509CertificateStore Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateStore_Import">Import Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />