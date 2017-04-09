# ApplicationPkcs7Mime.Decompress Method 
 

Decompresses the content.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Decompress()
```


#### Return Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The decompressed <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The "smime-type" parameter on the Content-Type header is not "compressed-data".</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Decompresses the content using the default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_Decompress">Decompress Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />