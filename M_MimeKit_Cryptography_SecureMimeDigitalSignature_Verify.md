# SecureMimeDigitalSignature.Verify Method 
 

Verifies the digital signature.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Verify()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the signature is valid; otherwise `false`.

#### Implements
<a href="M_MimeKit_Cryptography_IDigitalSignature_Verify">IDigitalSignature.Verify()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_MimeKit_Cryptography_DigitalSignatureVerifyException">DigitalSignatureVerifyException</a></td><td>An error verifying the signature has occurred.</td></tr></table>

## Remarks
Verifies the digital signature.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_SecureMimeDigitalSignature">SecureMimeDigitalSignature Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />