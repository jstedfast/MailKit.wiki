# CryptographyContext.EncryptionProtocol Property 
 

Gets the encryption protocol.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract string EncryptionProtocol { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The encryption protocol.

## Remarks

The encryption protocol is used by <a href="T_MimeKit_Cryptography_MultipartEncrypted">MultipartEncrypted</a> in order to determine what the protocol parameter of the Content-Type header should be.


## See Also


#### Reference
<a href="T_MimeKit_Cryptography_CryptographyContext">CryptographyContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />