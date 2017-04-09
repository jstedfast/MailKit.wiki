# IMailSpool.GetMessageCountAsync Method 
 

**Note: This API is now obsolete.**

Asynchronously get the number of messages available in the message spool.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use the Count property instead.")]
Task<int> GetMessageCountAsync(
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The number of available messages.

## Remarks
Asynchronously gets the number of messages available in the message spool.

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="N_MailKit">MailKit Namespace</a><br />