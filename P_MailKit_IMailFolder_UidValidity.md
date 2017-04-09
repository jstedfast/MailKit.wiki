# IMailFolder.UidValidity Property 
 

Get the Unique ID validity.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
uint UidValidity { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />The UID validity.

## Remarks

UIDs are only valid so long as the UID validity value remains unchanged. If and when the folder's UidValidity is changed, a client MUST discard its cache of UIDs along with any summary information that it may have and re-query the folder.

The UidValidity will only be set after the folder has been opened.


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />