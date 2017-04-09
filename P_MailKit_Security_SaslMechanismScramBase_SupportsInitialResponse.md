# SaslMechanismScramBase.SupportsInitialResponse Property 
 

Gets whether or not the mechanism supports an initial response (SASL-IR).

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public override bool SupportsInitialResponse { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the mechanism supports an initial response; otherwise, `false`.

## Remarks
SASL mechanisms that support sending an initial client response to the server should return 

#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanismScramBase">SaslMechanismScramBase Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />