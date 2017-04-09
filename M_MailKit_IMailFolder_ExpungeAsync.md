# IMailFolder.ExpungeAsync Method (IList(UniqueId), CancellationToken)
 

Asynchronously expunge the specified uids, permanently removing them from the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task ExpungeAsync(
	IList<UniqueId> uids,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The message uids.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks

Asynchronously expunges the specified uids, permanently removing them from the folder.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>Normally, an <a href="E_MailKit_IMailFolder_MessageExpunged">MessageExpunged</a> event will be emitted for each message that is expunged. However, if the mail store supports the quick resynchronization feature and it has been enabled via the <a href="M_MailKit_IMailStore_EnableQuickResync">EnableQuickResync(CancellationToken)</a> method, then the <a href="E_MailKit_IMailFolder_MessagesVanished">MessagesVanished</a> event will be emitted rather than the <a href="E_MailKit_IMailFolder_MessageExpunged">MessageExpunged</a> event.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_ExpungeAsync">ExpungeAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />