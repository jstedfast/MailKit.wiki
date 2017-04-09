# FilteredStream Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_IO_FilteredStream">FilteredStream</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public FilteredStream(
	Stream source
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The underlying stream to filter.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*source* is `null`.</td></tr></table>

## Remarks
Creates a filtered stream using the specified source stream.

## See Also


#### Reference
<a href="T_MimeKit_IO_FilteredStream">FilteredStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />