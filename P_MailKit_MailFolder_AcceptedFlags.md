# MailFolder.AcceptedFlags Property 
 

Get the accepted flags.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public MessageFlags AcceptedFlags { get; protected set; }
```


#### Property Value
Type: <a href="T_MailKit_MessageFlags">MessageFlags</a><br />The accepted flags.

#### Implements
<a href="P_MailKit_IMailFolder_AcceptedFlags">IMailFolder.AcceptedFlags</a><br />

## Remarks
The accepted flags are the message flags that will be accepted and persist for the current session. For the set of flags that will persist between sessions, see the <a href="P_MailKit_MailFolder_PermanentFlags">PermanentFlags</a> property.

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />