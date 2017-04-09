# DefaultSecureMimeContext.UpdateSecureMimeCapabilities Method 
 

Updates the known S/MIME capabilities of the client used by the recipient that owns the specified certificate.

**Namespace:**&nbsp;<a href="N_MimeKit_Cryptography">MimeKit.Cryptography</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override void UpdateSecureMimeCapabilities(
	X509Certificate certificate,
	EncryptionAlgorithm[] algorithms,
	DateTime timestamp
)
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: X509Certificate<br />The certificate.</dd><dt>algorithms</dt><dd>Type: <a href="T_MimeKit_Cryptography_EncryptionAlgorithm">MimeKit.Cryptography.EncryptionAlgorithm</a>[]<br />The encryption algorithm capabilities of the client (in preferred order).</dd><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The timestamp in coordinated universal time (UTC).</dd></dl>

## Remarks
Updates the known S/MIME capabilities of the client used by the recipient that owns the specified certificate.

## See Also


#### Reference
<a href="T_MimeKit_Cryptography_DefaultSecureMimeContext">DefaultSecureMimeContext Class</a><br /><a href="N_MimeKit_Cryptography">MimeKit.Cryptography Namespace</a><br />