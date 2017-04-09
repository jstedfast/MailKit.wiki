# PrivateKeyNotFoundException Constructor (String, String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_CertificateNotFoundException">CertificateNotFoundException</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public PrivateKeyNotFoundException(
	string keyid,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>keyid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The key id that could not be resolved to a valid certificate.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A message explaining the error.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*keyid* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Cryptography_PrivateKeyNotFoundException">PrivateKeyNotFoundException</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_PrivateKeyNotFoundException">PrivateKeyNotFoundException Class</a><br /><a href="Overload_MimeKit_Cryptography_PrivateKeyNotFoundException__ctor">PrivateKeyNotFoundException Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />