# Multipart Constructor (String)
 

Initializes a new instance of the <a href="T_MimeKit_Multipart">Multipart</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Multipart(
	string subtype
)
```


#### Parameters
&nbsp;<dl><dt>subtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The multipart media sub-type.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*subtype* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_Multipart">Multipart</a> with the specified subtype.

## See Also


#### Reference
<a href="T_MimeKit_Multipart">Multipart Class</a><br /><a href="Overload_MimeKit_Multipart__ctor">Multipart Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />