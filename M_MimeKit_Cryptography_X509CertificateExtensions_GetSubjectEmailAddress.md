# X509CertificateExtensions.GetSubjectEmailAddress Method 
 

Gets the subject email address of the certificate.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string GetSubjectEmailAddress(
	this X509Certificate certificate
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The certificate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The subject email address.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type X509Certificate. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*certificate* is `null`.</td></tr></table>

## Remarks
The email address component of the certificate's Subject identifier is sometimes used as a way of looking up certificates for a particular user if a fingerprint is not available.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateExtensions">X509CertificateExtensions Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />