# CharsetFilter Constructor (String, String)
 

Initializes a new instance of the <a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public CharsetFilter(
	string sourceEncodingName,
	string targetEncodingName
)
```


#### Parameters
&nbsp;<dl><dt>sourceEncodingName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Source encoding name.</dd><dt>targetEncodingName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Target encoding name.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*sourceEncodingName* is `null`.

-or-

*targetEncodingName* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>
The *sourceEncodingName* is not supported by the system.

-or-

The *targetEncodingName* is not supported by the system.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter</a> to convert text from the specified source encoding into the target charset encoding.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_CharsetFilter">CharsetFilter Class</a><br /><a href="Overload_MimeKit_IO_Filters_CharsetFilter__ctor">CharsetFilter Overload</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />