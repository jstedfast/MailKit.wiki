# MailFolder.UidNext Property 
 

Get the UID that the folder will assign to the next message that is added.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public Nullable<UniqueId> UidNext { get; protected set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The next UID.

#### Implements
<a href="P_MailKit_IMailFolder_UidNext">IMailFolder.UidNext</a><br />

## Remarks
This value will only be set after the folder has been opened.

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />