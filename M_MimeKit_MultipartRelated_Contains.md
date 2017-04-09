# MultipartRelated.Contains Method (Uri)
 

Checks if the <a href="T_MimeKit_MultipartRelated">MultipartRelated</a> contains a part matching the specified URI.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	Uri uri
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI of the MIME part.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified part exists; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uri* is `null`.</td></tr></table>

## Remarks
Determines whether or not the multipart/related entity contains a part matching the specified URI.

## See Also


#### Reference
<a href="T_MimeKit_MultipartRelated">MultipartRelated Class</a><br /><a href="Overload_MimeKit_MultipartRelated_Contains">Contains Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />