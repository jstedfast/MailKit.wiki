# SaslMechanismScramSha256.Hash Method 
 

Apply the cryptographic hash function.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected override byte[] Hash(
	byte[] str
)
```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />The results of the hash.

## Remarks
H(str): Apply the cryptographic hash function to the octet string "str", producing an octet string as a result. The size of the result depends on the hash result size for the hash function in use.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismScramSha256">SaslMechanismScramSha256 Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />