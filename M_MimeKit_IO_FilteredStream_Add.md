# FilteredStream.Add Method 
 

Adds the specified filter.

**Namespace:**&nbsp;<a href="N_MimeKit_IO">MimeKit.IO</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Add(
	IMimeFilter filter
)
```


#### Parameters
&nbsp;<dl><dt>filter</dt><dd>Type: <a href="T_MimeKit_IO_Filters_IMimeFilter">MimeKit.IO.Filters.IMimeFilter</a><br />The filter.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*filter* is `null`.</td></tr></table>

## Remarks
Adds the *filter* to the end of the list of filters that data will pass through as data is read from or written to the underlying source stream.

## See Also


#### Reference
<a href="T_MimeKit_IO_FilteredStream">FilteredStream Class</a><br /><a href="N_MimeKit_IO">MimeKit.IO Namespace</a><br />