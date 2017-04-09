# SaslMechanism.AuthMechanismRank Field
 

The supported authentication mechanisms in order of strongest to weakest.

**Namespace:**&nbsp;<a href="N_MailKit_Security">MailKit.Security</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static readonly string[] AuthMechanismRank
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]

## Remarks
Used by the various clients when authenticating via SASL to determine which order the SASL mechanisms supported by the server should be tried.

## See Also


#### Reference
<a href="T_MailKit_Security_SaslMechanism">SaslMechanism Class</a><br /><a href="N_MailKit_Security">MailKit.Security Namespace</a><br />