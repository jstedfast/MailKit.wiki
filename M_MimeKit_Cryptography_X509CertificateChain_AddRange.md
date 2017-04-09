# X509CertificateChain.AddRange Method 
 

Adds the specified range of certificates to the chain.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void AddRange(
	IEnumerable<X509Certificate> certificates
)
```


#### Parameters
&nbsp;<dl><dt>certificates</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(X509Certificate)<br />The certificates.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*certificates* is `null`.</td></tr></table>

## Remarks
Adds the specified range of certificates to the chain.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateChain">X509CertificateChain Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />