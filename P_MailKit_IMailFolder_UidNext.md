# IMailFolder.UidNext Property 
 

Get the UID that the next message that is added to the folder will be assigned.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Nullable<UniqueId> UidNext { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The next UID.

## Remarks
This value will only be set after the folder has been opened.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />