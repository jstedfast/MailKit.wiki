# IMailFolder.OpenAsync Method (FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)
 

Asynchronously opens the folder using the requested folder access.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<FolderAccess> OpenAsync(
	FolderAccess access,
	uint uidValidity,
	ulong highestModSeq,
	IList<UniqueId> uids,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>access</dt><dd>Type: <a href="T_MailKit_FolderAccess">MailKit.FolderAccess</a><br />The requested folder access.</dd><dt>uidValidity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The last known <a href="P_MailKit_IMailFolder_UidValidity">UidValidity</a> value.</dd><dt>highestModSeq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The last known <a href="P_MailKit_IMailFolder_HighestModSeq">HighestModSeq</a> value.</dd><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The last known list of unique message identifiers.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_FolderAccess">FolderAccess</a>)<br />The <a href="T_MailKit_FolderAccess">FolderAccess</a> state of the folder.

## Remarks

This variant of the <a href="M_MailKit_IMailFolder_OpenAsync">OpenAsync(FolderAccess, CancellationToken)</a> method is meant for quick resynchronization of the folder. Before calling this method, the <a href="M_MailKit_IMailStore_EnableQuickResync">EnableQuickResync(CancellationToken)</a> method MUST be called.

You should also make sure to add listeners to the <a href="E_MailKit_IMailFolder_MessagesVanished">MessagesVanished</a> and <a href="E_MailKit_IMailFolder_MessageFlagsChanged">MessageFlagsChanged</a> events to get notifications of changes since the last time the folder was opened.


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_OpenAsync">OpenAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />