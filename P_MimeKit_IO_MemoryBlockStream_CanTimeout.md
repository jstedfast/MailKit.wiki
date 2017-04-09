# MemoryBlockStream.CanTimeout Property 
 

Checks whether or not reading and writing to the stream can timeout.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override bool CanTimeout { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if reading and writing to the stream can timeout; otherwise, `false`.

## Remarks
The <a href="T_MimeKit_IO_MemoryBlockStream">MemoryBlockStream</a> does not support timing out.

## See Also


#### Reference
<a href="T_MimeKit_IO_MemoryBlockStream">MemoryBlockStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />