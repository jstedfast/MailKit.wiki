# IMailSpool.GetMessageSizeAsync Method (String, CancellationToken)
 

**Note: This API is now obsolete.**

Asynchronously get the size of the specified message, in bytes.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use GetMessageSizeAsync (int index, CancellationToken cancellationToken) instead.")]
Task<int> GetMessageSizeAsync(
	string uid,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The UID of the message.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The message size, in bytes.

## Remarks
Asynchronously gets the size of the specified message, in bytes.

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_GetMessageSizeAsync">GetMessageSizeAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />