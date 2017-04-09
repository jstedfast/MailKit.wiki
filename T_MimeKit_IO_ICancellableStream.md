# ICancellableStream Interface
 

An interface allowing for a cancellable stream reading operation.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public interface ICancellableStream
```

The ICancellableStream type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_ICancellableStream_Flush">Flush</a></td><td>
Clears all buffers for this stream and causes any buffered data to be written to the underlying device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_ICancellableStream_Read">Read</a></td><td>
Reads a sequence of bytes from the stream and advances the position within the stream by the number of bytes read.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_ICancellableStream_Write">Write</a></td><td>
Writes a sequence of bytes to the stream and advances the current position within this stream by the number of bytes written.</td></tr></table>&nbsp;
<a href="#icancellablestream-interface">Back to Top</a>

## Remarks

This interface is meant to extend the functionality of a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>, allowing the <a href="T_MimeKit_MimeParser">MimeParser</a> to have much finer-grained canellability.

When a custom stream implementation also implements this interface, the <a href="T_MimeKit_MimeParser">MimeParser</a> will opt to use this interface instead of the normal <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Read(Byte[], Int32, Int32)</a> API to read data from the stream.

This is really useful when parsing a message or other MIME entity directly from a network-based stream.


## See Also


#### Reference
<a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />