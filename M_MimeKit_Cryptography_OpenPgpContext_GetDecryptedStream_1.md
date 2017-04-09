# OpenPgpContext.GetDecryptedStream Method (Stream, DigitalSignatureCollection)
 

Decrypts the specified encryptedData and extracts the digital signers if the content was also signed.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Stream GetDecryptedStream(
	Stream encryptedData,
	out DigitalSignatureCollection signatures
)
```


#### Parameters
&nbsp;<dl><dt>encryptedData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The encrypted data.</dd><dt>signatures</dt><dd>Type: <a href="T_MimeKit_Cryptography_DigitalSignatureCollection">MimeKit.Cryptography.DigitalSignatureCollection</a><br />A list of digital signatures if the data was both signed and encrypted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The decrypted stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*encryptedData* is `null`.</td></tr><tr><td><a href="T_MimeKit_Cryptography_PrivateKeyNotFoundException">PrivateKeyNotFoundException</a></td><td>The private key could not be found to decrypt the stream.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The user chose to cancel the password prompt.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>3 bad attempts were made to unlock the secret key.</td></tr><tr><td>PgpException</td><td>An OpenPGP error occurred.</td></tr></table>

## Remarks
Decrypts the specified encryptedData and extracts the digital signers if the content was also signed.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_OpenPgpContext">OpenPgpContext Class</a><br /><a href="Overload_MimeKit_Cryptography_OpenPgpContext_GetDecryptedStream">GetDecryptedStream Overload</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />