# MimeEntity Constructor (String, String)
 

Initializes a new instance of the <a href="T_MimeKit_MimeEntity">MimeEntity</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected MimeEntity(
	string mediaType,
	string mediaSubtype
)
```


#### Parameters
&nbsp;<dl><dt>mediaType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media type.</dd><dt>mediaSubtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media subtype.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*mediaType* is `null`.

-or-

*mediaSubtype* is `null`.</td></tr></table>

## Remarks
Initializes the <a href="P_MimeKit_MimeEntity_ContentType">ContentType</a> based on the provided media type and subtype.

## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="Overload_MimeKit_MimeEntity__ctor">MimeEntity Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />