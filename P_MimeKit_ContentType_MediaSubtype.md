# ContentType.MediaSubtype Property 
 

Gets or sets the media subtype.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string MediaSubtype { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The media subtype.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr></table>

## Remarks
Represents the media subtype of the <a href="T_MimeKit_MimeEntity">MimeEntity</a>. Examples include `"html"`, `"jpeg"`, and `"octet-stream"`. This string should always be treated as case-insensitive.

## See Also


#### Reference
<a href="T_MimeKit_ContentType">ContentType Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />