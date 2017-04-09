# IMailFolder.AddFlagsAsync Method (IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)
 

Asynchronously add a set of flags to the specified messages.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task AddFlagsAsync(
	IList<int> indexes,
	MessageFlags flags,
	HashSet<string> userFlags,
	bool silent,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>indexes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The indexes of the messages.</dd><dt>flags</dt><dd>Type: <a href="T_MailKit_MessageFlags">MailKit.MessageFlags</a><br />The message flags to add.</dd><dt>userFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A set of user-defined flags to add.</dd><dt>silent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, no <a href="E_MailKit_IMailFolder_MessageFlagsChanged">MessageFlagsChanged</a> events will be emitted.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />An asynchronous task context.

## Remarks
Asynchronously adds a set of flags to the specified messages.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_AddFlagsAsync">AddFlagsAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />