# MessageFlagsChangedEventArgs Constructor (Int32, UniqueId, MessageFlags, HashSet(String), UInt64)
 

Initializes a new instance of the <a href="T_MailKit_MessageFlagsChangedEventArgs">MessageFlagsChangedEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public MessageFlagsChangedEventArgs(
	int index,
	UniqueId uid,
	MessageFlags flags,
	HashSet<string> userFlags,
	ulong modseq
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The message index.</dd><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique id of the message.</dd><dt>flags</dt><dd>Type: <a href="T_MailKit_MessageFlags">MailKit.MessageFlags</a><br />The message flags.</dd><dt>userFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The user-defined message flags.</dd><dt>modseq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The modification sequence value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*userFlags* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_MessageFlagsChangedEventArgs">MessageFlagsChangedEventArgs</a>.

## See Also


#### Reference
<a href="T_MailKit_MessageFlagsChangedEventArgs">MessageFlagsChangedEventArgs Class</a><br /><a href="Overload_MailKit_MessageFlagsChangedEventArgs__ctor">MessageFlagsChangedEventArgs Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />