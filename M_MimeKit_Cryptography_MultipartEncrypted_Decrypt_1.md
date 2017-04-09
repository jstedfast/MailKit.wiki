# MultipartEncrypted.Decrypt Method (DigitalSignatureCollection)
 

Decrypts the <a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted</a> part.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Decrypt(
	out DigitalSignatureCollection signatures
)
```


#### Parameters
&nbsp;<dl><dt>signatures</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">MimeKit.Cryptography.DigitalSignatureCollection</a><br />A list of digital signatures if the data was both signed and encrypted.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The decrypted entity.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>
The `protocol` parameter was not specified.

-or-

The multipart is malformed in some way.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>A suitable <a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext</a> for decrypting could not be found.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PrivateKeyNotFoundException">PrivateKeyNotFoundException</a></td><td>The private key could not be found to decrypt the encrypted data.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The user chose to cancel the password prompt.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>3 bad attempts were made to unlock the secret key.</td></tr></table>

## Remarks
Decrypts the <a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted</a> and extracts any digital signatures in cases where the content was also signed.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted Class</a><br /><a href="Overload_MimeKit_Cryptography_MultipartEncrypted_Decrypt">Decrypt Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />