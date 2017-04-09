# ContentType Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_ContentType">ContentType</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ContentType(
	string mediaType,
	string mediaSubtype
)
```


#### Parameters
&nbsp;<dl><dt>mediaType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Media type.</dd><dt>mediaSubtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Media subtype.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*mediaType* is `null`.

-or-

*mediaSubtype* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_ContentType">ContentType</a> based on the media type and subtype provided.

## See Also


#### Reference
<a href="T_MimeKit_ContentType">ContentType Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />