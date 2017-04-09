# ContentType.Matches Method 
 

**Note: This API is now obsolete.**

Checks if the this instance of <a href="T_MimeKit_ContentType">ContentType</a> matches the specified media type and subtype.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use IsMimeType (string mediaType, string mediaSubtype) instead.")]
public bool Matches(
	string mediaType,
	string mediaSubtype
)
```


#### Parameters
&nbsp;<dl><dt>mediaType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media type.</dd><dt>mediaSubtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The media subtype.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the <a href="T_MimeKit_ContentType">ContentType</a> matches the provided media type and subtype.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*mediaType* is `null`.

-or-

*mediaSubtype* is `null`.</td></tr></table>

## Remarks
If the specified *mediaType* or *mediaSubtype* are `"*"`, they match anything.

## See Also


#### Reference
<a href="T_MimeKit_ContentType">ContentType Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />