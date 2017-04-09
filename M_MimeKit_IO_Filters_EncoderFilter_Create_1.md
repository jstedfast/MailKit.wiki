# EncoderFilter.Create Method (String)
 

Create a filter that will encode using specified encoding.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static IMimeFilter Create(
	string name
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the encoding to create a filter for.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_IO_Filters_IMimeFilter">IMimeFilter</a><br />A new encoder filter.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*name* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_IO_Filters_EncoderFilter">EncoderFilter</a> for the specified encoding.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_EncoderFilter">EncoderFilter Class</a><br /><a href="Overload_MimeKit_IO_Filters_EncoderFilter_Create">Create Overload</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />