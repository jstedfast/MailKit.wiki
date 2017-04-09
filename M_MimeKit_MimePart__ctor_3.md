# MimePart Constructor (String)
 

Initializes a new instance of the <a href="T_MimeKit_MimePart">MimePart</a> class with the specified content type.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimePart(
	string contentType
)
```


#### Parameters
&nbsp;<dl><dt>contentType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The content type.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*contentType* is `null`.</td></tr><tr><td><a href="T_MimeKit_ParseException">ParseException</a></td><td>*contentType* could not be parsed.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_MimePart">MimePart</a> with the specified Content-Type value.

## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="Overload_MimeKit_MimePart__ctor">MimePart Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />