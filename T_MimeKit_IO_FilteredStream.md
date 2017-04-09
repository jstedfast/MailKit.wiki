# FilteredStream Class
 

A stream which filters data as it is read or written.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.IO.FilteredStream<br />
**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class FilteredStream : Stream, 
	ICancellableStream
```

The FilteredStream type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream__ctor">FilteredStream</a></td><td>
Initializes a new instance of the FilteredStream class.</td></tr></table>&nbsp;
<a href="#filteredstream-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_CanRead">CanRead</a></td><td>
Checks whether or not the stream supports reading.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/0cde30tt" target="_blank">Stream.CanRead</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_CanSeek">CanSeek</a></td><td>
Checks whether or not the stream supports seeking.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/23ke5bx8" target="_blank">Stream.CanSeek</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_CanTimeout">CanTimeout</a></td><td>
Checks whether or not I/O operations can timeout.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/e1393y88" target="_blank">Stream.CanTimeout</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_CanWrite">CanWrite</a></td><td>
Checks whether or not the stream supports writing.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/a83yafhb" target="_blank">Stream.CanWrite</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_Length">Length</a></td><td>
Gets the length of the stream, in bytes.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/s11f0b46" target="_blank">Stream.Length</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_Position">Position</a></td><td>
Gets or sets the current position within the stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9936z61" target="_blank">Stream.Position</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_ReadTimeout">ReadTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to read before timing out.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7c9eh21k" target="_blank">Stream.ReadTimeout</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_Source">Source</a></td><td>
Gets the underlying source stream.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_IO_FilteredStream_WriteTimeout">WriteTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to write before timing out.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/47k15968" target="_blank">Stream.WriteTimeout</a>.)</td></tr></table>&nbsp;
<a href="#filteredstream-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Add">Add</a></td><td>
Adds the specified filter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1atfd1k6" target="_blank">BeginRead</a></td><td>
Begins an asynchronous read operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yhk84w80" target="_blank">BeginWrite</a></td><td>
Begins an asynchronous write operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4sa733cf" target="_blank">Close</a></td><td>
Closes the current stream and releases any resources (such as sockets and file handles) associated with the current stream. Instead of calling this method, ensure that the stream is properly disposed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Contains">Contains</a></td><td>
Checks if the filtered stream contains the specified filter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd782932" target="_blank">CopyTo(Stream)</a></td><td>
Reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd783870" target="_blank">CopyTo(Stream, Int32)</a></td><td>
Reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh159084" target="_blank">CopyToAsync(Stream)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137801" target="_blank">CopyToAsync(Stream, Int32)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh158751" target="_blank">CopyToAsync(Stream, Int32, CancellationToken)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size and cancellation token.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sk94aky6" target="_blank">CreateWaitHandle</a></td><td> **Obsolete. **
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms227422" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_IO_FilteredStream_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the FilteredStream and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms143450" target="_blank">Stream.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h3w78864" target="_blank">EndRead</a></td><td>
Waits for the pending asynchronous read to complete. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wdw3d87b" target="_blank">EndWrite</a></td><td>
Ends an asynchronous write operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Flush">Flush()</a></td><td>
Clears all buffers for this stream and causes any buffered data to be written to the underlying device.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ke2cwez4" target="_blank">Stream.Flush()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Flush_1">Flush(CancellationToken)</a></td><td>
Clears all buffers for this stream and causes any buffered data to be written to the underlying device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh193384" target="_blank">FlushAsync()</a></td><td>
Asynchronously clears all buffers for this stream and causes any buffered data to be written to the underlying device.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh138277" target="_blank">FlushAsync(CancellationToken)</a></td><td>
Asynchronously clears all buffers for this stream, causes any buffered data to be written to the underlying device, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd383692" target="_blank">ObjectInvariant</a></td><td> **Obsolete. **
Provides support for a <a href="http://msdn2.microsoft.com/en-us/library/dd412891" target="_blank">Contract</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Read">Read(Byte[], Int32, Int32)</a></td><td>
Reads a sequence of bytes from the stream and advances the position within the stream by the number of bytes read.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Stream.Read(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Read_1">Read(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Reads a sequence of bytes from the stream and advances the position within the stream by the number of bytes read.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh193669" target="_blank">ReadAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream, advances the position within the stream by the number of bytes read, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5k3tk84z" target="_blank">ReadByte</a></td><td>
Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Remove">Remove</a></td><td>
Remove the specified filter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Seek">Seek</a></td><td>
Sets the position within the current stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/x3d54zs7" target="_blank">Stream.Seek(Int64, SeekOrigin)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_SetLength">SetLength</a></td><td>
Sets the length of the stream.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7c2w1ac6" target="_blank">Stream.SetLength(Int64)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Write">Write(Byte[], Int32, Int32)</a></td><td>
Writes a sequence of bytes to the stream and advances the current position within this stream by the number of bytes written.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/xsfehx6h" target="_blank">Stream.Write(Byte[], Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_IO_FilteredStream_Write_1">Write(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Writes a sequence of bytes to the stream and advances the current position within this stream by the number of bytes written.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137799" target="_blank">WriteAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream, advances the current position within this stream by the number of bytes written, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/015bdtez" target="_blank">WriteByte</a></td><td>
Writes a byte to the current position in the stream and advances the position within the stream by one byte.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#filteredstream-class">Back to Top</a>

## Remarks
Passes data through each <a href="T_MimeKit_IO_Filters_IMimeFilter">IMimeFilter</a> as the data is read or written.

## See Also


#### Reference
<a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />