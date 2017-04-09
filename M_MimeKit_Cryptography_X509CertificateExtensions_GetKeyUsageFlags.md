# X509CertificateExtensions.GetKeyUsageFlags Method 
 

Gets the key usage flags.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static X509KeyUsageFlags GetKeyUsageFlags(
	this X509Certificate certificate
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The certificate.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_X509KeyUsageFlags">X509KeyUsageFlags</a><br />The key usage flags.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type X509Certificate. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*certificate* is `null`.</td></tr></table>

## Remarks
The X.509 Key Usage Flags are used to determine which operations a certificate may be used for.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateExtensions">X509CertificateExtensions Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />