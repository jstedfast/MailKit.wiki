# ApplicationPkcs7Mime.Import Method 
 

Imports the certificates contained in the content.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Import(
	SecureMimeContext ctx
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_SecureMimeContext">MimeKit.Cryptography.SecureMimeContext</a><br />The S/MIME context to import certificates into.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*ctx* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The "smime-type" parameter on the Content-Type header is not "certs-only".</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Imports the certificates contained in the content.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />