# IMailFolder.RemoveFlagsAsync Method (IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)
 

Asynchronously remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
Task<IList<int>> RemoveFlagsAsync(
	IList<int> indexes,
	ulong modseq,
	MessageFlags flags,
	HashSet<string> userFlags,
	bool silent,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>indexes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The indexes of the messages.</dd><dt>modseq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The mod-sequence value.</dd><dt>flags</dt><dd>Type: <a href="T_MailKit_MessageFlags">MailKit.MessageFlags</a><br />The message flags to remove.</dd><dt>userFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A set of user-defined flags to remove.</dd><dt>silent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, no <a href="E_MailKit_IMailFolder_MessageFlagsChanged">MessageFlagsChanged</a> events will be emitted.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))<br />The indexes of the messages that were not updated.

## Remarks
Asynchronously removes a set of flags from the specified messages only if their mod-sequence value is less than the specified value.

## See Also


#### Reference
<a href="T_MailKit_IMailFolder">IMailFolder Interface</a><br /><a href="Overload_MailKit_IMailFolder_RemoveFlagsAsync">RemoveFlagsAsync Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />