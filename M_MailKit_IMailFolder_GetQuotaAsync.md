# IMailFolder.GetQuotaAsync Method 
 

Asynchronously get the quota information for the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<FolderQuota> GetQuotaAsync(
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_MailKit_FolderQuota">FolderQuota</a>)<br />The folder quota.

## Remarks

Asynchronously gets the quota information for the folder.

To determine if a quotas are supported, check the <a href="P_MailKit_IMailStore_SupportsQuotas">SupportsQuotas</a> property.


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />