# X509CertificateChain Constructor (IEnumerable(X509Certificate))
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_X509CertificateChain">X509CertificateChain</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public X509CertificateChain(
	IEnumerable<X509Certificate> collection
)
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(X509Certificate)<br />A collection of certificates.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*collection* is `null`.</td></tr></table>

## Remarks
Creates a new X.509 certificate chain based on the specified collection of certificates.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateChain">X509CertificateChain Class</a><br /><a href="Overload_MimeKit_Cryptography_X509CertificateChain__ctor">X509CertificateChain Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />