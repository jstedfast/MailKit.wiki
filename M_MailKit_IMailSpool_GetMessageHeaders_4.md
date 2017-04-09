# IMailSpool.GetMessageHeaders Method (String, CancellationToken)
 

**Note: This API is now obsolete.**

Get the headers for the specified message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use GetMessageHeaders (int index, CancellationToken cancellationToken) instead.")]
HeaderList GetMessageHeaders(
	string uid,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The UID of the message.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_HeaderList">HeaderList</a><br />The message headers.

## Remarks
Gets the headers for the specified message.

## See Also


#### Reference
<a href="T_MailKit_IMailSpool">IMailSpool Interface</a><br /><a href="Overload_MailKit_IMailSpool_GetMessageHeaders">GetMessageHeaders Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />