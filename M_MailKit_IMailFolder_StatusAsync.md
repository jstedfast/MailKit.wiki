# IMailFolder.StatusAsync Method 
 

Asynchronously update the values of the specified items.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task StatusAsync(
	StatusItems items,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_MailKit_StatusItems">MailKit.StatusItems</a><br />The items to update.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks

Updates the values of the specified items.

The <a href="M_MailKit_IMailFolder_Status">Status(StatusItems, CancellationToken)</a> method MUST NOT be used on a folder that is already in the opened state. Instead, other ways of getting the desired information should be used.

For example, a common use for the <a href="M_MailKit_IMailFolder_Status">Status(StatusItems, CancellationToken)</a> method is to get the number of unread messages in the folder. When the folder is open, however, it is possible to use the <a href="M_MailKit_IMailFolder_Search_5">Search(SearchQuery, CancellationToken)</a> method to query for the list of unread messages.


## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />