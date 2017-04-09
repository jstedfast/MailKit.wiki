# CharsetFilter Constructor (Int32, Int32)
 

Initializes a new instance of the <a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public CharsetFilter(
	int sourceCodePage,
	int targetCodePage
)
```


#### Parameters
&nbsp;<dl><dt>sourceCodePage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Source code page.</dd><dt>targetCodePage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Target code page.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*sourceCodePage* is less than zero or greater than 65535.

-or-

*targetCodePage* is less than zero or greater than 65535.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>
The *sourceCodePage* is not supported by the system.

-or-

The *targetCodePage* is not supported by the system.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter</a> to convert text from the specified source encoding into the target charset encoding.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter Class</a><br /><a href="Overload_MimeKit_IO_Filters_CharsetFilter__ctor">CharsetFilter Overload</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />