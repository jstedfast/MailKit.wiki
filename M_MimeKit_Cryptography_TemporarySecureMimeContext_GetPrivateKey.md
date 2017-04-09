# TemporarySecureMimeContext.GetPrivateKey Method 
 

Gets the private key for the certificate matching the specified selector.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override AsymmetricKeyParameter GetPrivateKey(
	IX509Selector selector
)
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: IX509Selector<br />The search criteria for the private key.</dd></dl>

#### Return Value
Type: AsymmetricKeyParameter<br />The private key on success; otherwise `null`.

## Remarks
Gets the private key for the first certificate that matches the specified selector.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_TemporarySecureMimeContext">TemporarySecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />