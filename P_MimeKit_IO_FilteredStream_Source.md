# FilteredStream.Source Property 
 

Gets the underlying source stream.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Stream Source { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The underlying source stream.

## Remarks
In general, it is not a good idea to manipulate the underlying source stream because most <a href="T_MimeKit_IO_Filters_IMimeFilter">IMimeFilter</a>s store important state about previous bytes read from or written to the source stream.

## See Also


#### Reference
<a href="T_MimeKit_IO_FilteredStream">FilteredStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />