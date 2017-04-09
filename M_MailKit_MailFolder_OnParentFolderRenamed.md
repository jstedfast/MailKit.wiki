# MailFolder.OnParentFolderRenamed Method 
 

Notifies the folder that a parent folder has been renamed.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
protected virtual void OnParentFolderRenamed()
```


## Remarks
<a href="T_MailKit_IMailFolder">IMailFolder</a> implementations should override this method to update their state (such as updating their <a href="P_MailKit_MailFolder_FullName">FullName</a> property).

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />