# TemporarySecureMimeContext.GetCertificate Method 
 

Gets the X.509 certificate matching the specified selector.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override X509Certificate GetCertificate(
	IX509Selector selector
)
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: IX509Selector<br />The search criteria for the certificate.</dd></dl>

#### Return Value
Type: X509Certificate<br />The certificate on success; otherwise `null`.

## Remarks
Gets the first certificate that matches the specified selector.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_TemporarySecureMimeContext">TemporarySecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />