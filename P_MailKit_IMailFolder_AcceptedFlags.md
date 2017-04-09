# IMailFolder.AcceptedFlags Property 
 

Get the accepted flags.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
MessageFlags AcceptedFlags { get; }
```


#### Property Value
Type: <a href="T_MailKit_MessageFlags">MessageFlags</a><br />The accepted flags.

## Remarks
The accepted flags are the message flags that will be accepted and persist for the current session. For the set of flags that will persist between sessions, see the <a href="P_MailKit_IMailFolder_PermanentFlags">PermanentFlags</a> property.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />