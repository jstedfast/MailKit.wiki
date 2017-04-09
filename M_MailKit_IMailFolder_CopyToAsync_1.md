# IMailFolder.CopyToAsync Method (IList(UniqueId), IMailFolder, CancellationToken)
 

Asynchronously copy the specified messages to the destination folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<UniqueIdMap> CopyToAsync(
	IList<UniqueId> uids,
	IMailFolder destination,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />The UIDs of the messages to copy.</dd><dt>destination</dt><dd>Type: <a href="T_MailKit_IMailFolder">MailKit.IMailFolder</a><br />The destination folder.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_UniqueIdMap">UniqueIdMap</a>)<br />The UID mapping of the messages in the destination folder, if available; otherwise an empty mapping.

## Remarks
Asynchronously copies the specified messages to the destination folder.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_CopyToAsync">CopyToAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />