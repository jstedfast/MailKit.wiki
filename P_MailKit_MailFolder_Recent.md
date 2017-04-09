# MailFolder.Recent Property 
 

Get the number of recently added messages in the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public int Recent { get; protected set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of recently added messages.

#### Implements
<a href="P_MailKit_IMailFolder_Recent">IMailFolder.Recent</a><br />

## Remarks

Gets the number of recently delivered messages in the folder.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>This value will only be set after calling <a href="M_MailKit_MailFolder_Status">Status(StatusItems, CancellationToken)</a> with <a href="T_MailKit_StatusItems">Recent</a> or by opening the folder.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />