# MultipartRelated.Root Property 
 

Gets or sets the root document of the multipart/related part and the appropriate Content-Type parameters.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Root { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The root MIME part.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr></table>

## Remarks

Gets or sets the root document that references the other MIME parts within the multipart/related.

When getting the root document, the `"start"` parameter of the Content-Type header is used to determine which of the parts is the root. If the `"start"` parameter does not exist or does not reference any of the child parts, then the first child is assumed to be the root.

When setting the root document MIME part, the Content-Type header of the multipart/related part is also updated with a appropriate `"start"` and `"type"` parameters.


## See Also


#### Reference
<a href="T_MimeKit_MultipartRelated">MultipartRelated Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />