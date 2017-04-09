# MultipartSigned.Verify Method (CryptographyContext)
 

Verifies the multipart/signed part.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public DigitalSignatureCollection Verify(
	CryptographyContext ctx
)
```


#### Parameters
&nbsp;<dl><dt>ctx</dt><dd>Type: <a href="T_MimeKit_Cryptography_CryptographyContext">MimeKit.Cryptography.CryptographyContext</a><br />The cryptography context to use for verifying the signature.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">DigitalSignatureCollection</a><br />A signer info collection.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*ctx* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>The multipart is malformed in some way.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>*ctx* does not support verifying the signature part.</td></tr><tr><td>CmsException</td><td>An error occurred in the cryptographic message syntax subsystem.</td></tr></table>

## Remarks
Verifies the multipart/signed part using the supplied cryptography context.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_MultipartSigned">MultipartSigned Class</a><br /><a href="Overload_MimeKit_Cryptography_MultipartSigned_Verify">Verify Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />