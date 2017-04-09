# ContentType.Boundary Property 
 

Gets or sets the boundary parameter.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string Boundary { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The boundary.

## Remarks
This is a special parameter on <a href="T_MimeKit_Multipart">Multipart</a> entities, designating to the parser a unique string that should be considered the boundary marker for each sub-part.

## See Also


#### Reference
<a href="T_MimeKit_ContentType">ContentType Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />