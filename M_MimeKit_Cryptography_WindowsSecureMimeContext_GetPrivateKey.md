# WindowsSecureMimeContext.GetPrivateKey Method 
 

Gets the private key based on the provided selector.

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
Gets the private key based on the provided selector.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_WindowsSecureMimeContext">WindowsSecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />