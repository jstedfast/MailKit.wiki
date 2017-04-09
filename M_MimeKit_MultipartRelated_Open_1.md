# MultipartRelated.Open Method (Uri, String, String)
 

Opens a stream for reading the decoded content of the MIME part specified by the provided URI.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Stream Open(
	Uri uri,
	out string mimeType,
	out string charset
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI.</dd><dt>mimeType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The mime-type of the content.</dd><dt>charset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The charset of the content (if the content is text-based)</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />A stream for reading the decoded content of the MIME part specified by the provided URI.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uri* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>The MIME part for the specified URI could not be found.</td></tr></table>

## Remarks
Opens a stream for reading the decoded content of the MIME part specified by the provided URI.

## See Also


#### Reference
<a href="T_MimeKit_MultipartRelated">MultipartRelated Class</a><br /><a href="Overload_MimeKit_MultipartRelated_Open">Open Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />