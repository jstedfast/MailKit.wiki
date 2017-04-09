# IMailFolder.GetSubfolders Method (StatusItems, Boolean, CancellationToken)
 

Get the subfolders.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
IEnumerable<IMailFolder> GetSubfolders(
	StatusItems items,
	bool subscribedOnly = false,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_MailKit_StatusItems">MailKit.StatusItems</a><br />The status items to pre-populate.</dd><dt>subscribedOnly (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, only subscribed folders will be listed.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_MailKit_IMailFolder">IMailFolder</a>)<br />The subfolders.

## Remarks

Gets the subfolders as well as queries the server for the status of the requested items.

When the *items* argument is non-empty, this has the equivalent functionality of calling <a href="M_MailKit_IMailFolder_GetSubfolders_1">GetSubfolders(Boolean, CancellationToken)</a> and then calling <a href="M_MailKit_IMailFolder_Status">Status(StatusItems, CancellationToken)</a> on each of the returned folders.
&nbsp;<table><tr><th>![Tip](media/AlertNote.png) Tip</th></tr><tr><td>Using this method is potentially more efficient than querying the status of each returned folder.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_GetSubfolders">GetSubfolders Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />