# BoundStream.Dispose Method (Boolean)
 

Releases the unmanaged resources used by the <a href="T_MimeKit_IO_BoundStream">BoundStream</a> and optionally releases the managed resources.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override void Dispose(
	bool disposing
)
```


#### Parameters
&nbsp;<dl><dt>disposing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to release both managed and unmanaged resources; `false` to release only the unmanaged resources.</dd></dl>

## Remarks
If the <a href="P_MimeKit_IO_BoundStream_LeaveOpen">LeaveOpen</a> property is `false`, then the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a> is also disposed.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="Overload_MimeKit_IO_BoundStream_Dispose">Dispose Overload</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />