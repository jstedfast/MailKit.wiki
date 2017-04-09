# ChainedStream.CanRead Property 
 

Checks whether or not the stream supports reading.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override bool CanRead { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the stream supports reading; otherwise, `false`.

## Remarks
The <a href="T_MimeKit_IO_ChainedStream">ChainedStream</a> only supports reading if all of its streams support it.

## See Also


#### Reference
<a href="T_MimeKit_IO_ChainedStream">ChainedStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />