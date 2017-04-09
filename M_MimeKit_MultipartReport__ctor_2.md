# MultipartReport Constructor (String, Object[])
 

Initializes a new instance of the <a href="T_MimeKit_MultipartReport">MultipartReport</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MultipartReport(
	string reportType,
	params Object[] args
)
```


#### Parameters
&nbsp;<dl><dt>reportType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The type of the report.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />An array of initialization parameters: headers and MIME entities.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*reportType* is `null`.

-or-

*args* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*args* contains one or more arguments of an unknown type.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_MultipartReport">MultipartReport</a> part.

## See Also


#### Reference
<a href="T_MimeKit_MultipartReport">MultipartReport Class</a><br /><a href="Overload_MimeKit_MultipartReport__ctor">MultipartReport Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />