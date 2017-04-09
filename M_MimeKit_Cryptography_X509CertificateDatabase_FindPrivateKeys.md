# X509CertificateDatabase.FindPrivateKeys Method 
 

Finds the private keys matching the specified selector.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<AsymmetricKeyParameter> FindPrivateKeys(
	IX509Selector selector
)
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: IX509Selector<br />The match selector or `null` to return all private keys.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(AsymmetricKeyParameter)<br />The matching certificates.

#### Implements
<a href="M_MimeKit_Cryptography_IX509CertificateDatabase_FindPrivateKeys">IX509CertificateDatabase.FindPrivateKeys(IX509Selector)</a><br />

## Remarks
Searches the database for certificate records matching the selector, returning the private keys for each matching record.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_X509CertificateDatabase">X509CertificateDatabase Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />