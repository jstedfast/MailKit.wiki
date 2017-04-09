# CmsSigner Constructor (String, String)
 

Initializes a new instance of the <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public CmsSigner(
	string fileName,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The raw certificate and key data in pkcs12 format.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The password to unlock the stream.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*fileName* is `null`.

-or-

*password* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*fileName* is a zero-length string, contains only white space, or contains one or more invalid characters as defined by <a href="http://msdn2.microsoft.com/en-us/library/94t917yh" target="_blank">InvalidPathChars</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a></td><td>*fileName* is an invalid file path.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>The specified file path could not be found.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The user does not have access to read the specified file.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner</a>, loading the X.509 certificate and private key from the specified file.

The initial value of the <a href="T_MimeKit_Cryptography_DigestAlgorithm">DigestAlgorithm</a> will be set to <a href="T_MimeKit_Cryptography_DigestAlgorithm">Sha1</a> and both the <a href="P_MimeKit_Cryptography_CmsSigner_SignedAttributes">SignedAttributes</a> and <a href="P_MimeKit_Cryptography_CmsSigner_UnsignedAttributes">UnsignedAttributes</a> properties will be initialized to empty tables.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CmsSigner">CmsSigner Class</a><br /><a href="Overload_MimeKit_Cryptography_CmsSigner__ctor">CmsSigner Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />