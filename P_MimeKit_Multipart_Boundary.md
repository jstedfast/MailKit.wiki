# Multipart.Boundary Property 
 

Gets or sets the boundary.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string Boundary { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The boundary.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr></table>

## Remarks
Gets or sets the boundary parameter on the Content-Type header.

## See Also


#### Reference
<a href="T_MimeKit_Multipart">Multipart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />