# ModSeqChangedEventArgs Constructor (Int32, UniqueId, UInt64)
 

Initializes a new instance of the <a href="T_MailKit_ModSeqChangedEventArgs">ModSeqChangedEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public ModSeqChangedEventArgs(
	int index,
	UniqueId uid,
	ulong modseq
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The message index.</dd><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique id of the message.</dd><dt>modseq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The modification sequence value.</dd></dl>

## Remarks
Creates a new <a href="T_MailKit_ModSeqChangedEventArgs">ModSeqChangedEventArgs</a>.

## See Also


#### Reference
<a href="T_MailKit_ModSeqChangedEventArgs">ModSeqChangedEventArgs Class</a><br /><a href="Overload_MailKit_ModSeqChangedEventArgs__ctor">ModSeqChangedEventArgs Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />