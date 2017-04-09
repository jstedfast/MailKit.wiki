# SaslMechanismScramSha256.CreateHMAC Method 
 

Create the HMAC context.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected override KeyedHashAlgorithm CreateHMAC(
	byte[] key
)
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The secret key.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/k61y38s8" target="_blank">KeyedHashAlgorithm</a><br />The HMAC context.

## Remarks
Creates the HMAC context using the secret key.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismScramSha256">SaslMechanismScramSha256 Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />