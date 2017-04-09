# IMailFolder.AddLabels Method (UniqueId, IList(String), Boolean, CancellationToken)
 

Add a set of labels to the specified message.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
void AddLabels(
	UniqueId uid,
	IList<string> labels,
	bool silent,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The UID of the message.</dd><dt>labels</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The labels to add.</dd><dt>silent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, no <a href="E_MailKit_IMailFolder_MessageFlagsChanged">MessageFlagsChanged</a> events will be emitted.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

## Remarks
Adds a set of labels to the specified message.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_AddLabels">AddLabels Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />