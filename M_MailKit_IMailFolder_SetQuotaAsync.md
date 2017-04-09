# IMailFolder.SetQuotaAsync Method 
 

Asynchronously set the quota limits for the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<FolderQuota> SetQuotaAsync(
	Nullable<uint> messageLimit,
	Nullable<uint> storageLimit,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>messageLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />If not `null`, sets the maximum number of messages to allow.</dd><dt>storageLimit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>)<br />If not `null`, sets the maximum storage size (in kilobytes).</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_FolderQuota">FolderQuota</a>)<br />The updated folder quota.

## Remarks

Asynchronously sets the quota limits for the folder.

To determine if a quotas are supported, check the <a href="P_MailKit_IMailStore_SupportsQuotas">SupportsQuotas</a> property.


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />