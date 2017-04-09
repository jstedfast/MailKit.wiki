# MailStore.Inbox Property 
 

Get the Inbox folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract IMailFolder Inbox { get; }
```


#### Property Value
Type: <a href="T_MailKit_IMailFolder">IMailFolder</a><br />The Inbox folder.

#### Implements
<a href="P_MailKit_IMailStore_Inbox">IMailStore.Inbox</a><br />

## Remarks

The Inbox folder is the default folder and always exists on the mail store.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This property will only be available after the client has been authenticated.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_MailStore">MailStore Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />