# ApplicationPkcs7Mime.Verify Method (MimeEntity)
 

Verifies the signed-data and returns the unencapsulated <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DigitalSignatureCollection Verify(
	out MimeEntity entity
)
```


#### Parameters
&nbsp;<dl><dt>entity</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The unencapsulated entity.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">DigitalSignatureCollection</a><br />The list of digital signatures.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The "smime-type" parameter on the Content-Type header is not "signed-data".</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Verifies the signed-data using the default <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> and returns the unencapsulated <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime Class</a><br /><a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_Verify">Verify Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />