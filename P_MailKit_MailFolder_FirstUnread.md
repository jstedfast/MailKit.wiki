# MailFolder.FirstUnread Property 
 

Get the index of the first unread message in the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public int FirstUnread { get; protected set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the first unread message.

#### Implements
<a href="P_MailKit_IMailFolder_FirstUnread">IMailFolder.FirstUnread</a><br />

## Remarks
This value will only be set after the folder has been opened.

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />