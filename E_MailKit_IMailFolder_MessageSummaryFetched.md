# IMailFolder.MessageSummaryFetched Event
 

Occurs when a message summary is fetched from the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
event EventHandler<MessageSummaryFetchedEventArgs> MessageSummaryFetched
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_MailKit_MessageSummaryFetchedEventArgs">MessageSummaryFetchedEventArgs</a>)

## Remarks

Emitted when a message summary is fetched from the folder.

When multiple message summaries are being fetched from a remote folder, it is possible that the connection will drop or some other exception will occur, causing the Fetch method to fail, requiring the client to request the same set of message summaries again after it reconnects. This is obviously inefficient. To alleviate this potential problem, this event will be emitted as soon as the <a href="T_MailKit_IMailFolder">IMailFolder</a> successfully retrieves the complete <a href="T_MailKit_IMessageSummary">IMessageSummary</a> for each requested message.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>The <a href="Overload_MailKit_IMailFolder_Fetch.htm">Fetch</a> methods will return a list of all message summaries that any information was retrieved for, regardless of whether or not all of the requested items were fetched, therefore there may be a discrepency between the number of times this event is emitetd and the number of summary items returned from the Fetch method.</td></tr></table>

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />