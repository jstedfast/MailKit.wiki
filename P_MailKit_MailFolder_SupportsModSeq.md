# MailFolder.SupportsModSeq Property 
 

Get whether or not the folder supports mod-sequences.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool SupportsModSeq { get; protected set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if supports mod-sequences; otherwise, `false`.

#### Implements
<a href="P_MailKit_IMailFolder_SupportsModSeq">IMailFolder.SupportsModSeq</a><br />

## Remarks

If mod-sequences are not supported by the folder, then all of the APIs that take a modseq argument will throw <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a> and should not be used.


## See Also


#### Reference
<a href="T_MailKit_MailFolder">MailFolder Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />