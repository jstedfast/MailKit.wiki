# BoundStream.CanWrite Property 
 

Checks whether or not the stream supports writing.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override bool CanWrite { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the stream supports writing; otherwise, `false`.

## Remarks
The <a href="T_MimeKit_IO_BoundStream">BoundStream</a> will only support writing if the <a href="P_MimeKit_IO_BoundStream_BaseStream">BaseStream</a> supports it.

## See Also


#### Reference
<a href="T_MimeKit_IO_BoundStream">BoundStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />