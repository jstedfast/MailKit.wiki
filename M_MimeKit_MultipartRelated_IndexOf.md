# MultipartRelated.IndexOf Method (Uri)
 

Gets the index of the part matching the specified URI.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int IndexOf(
	Uri uri
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI of the MIME part.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the part matching the specified URI if found; otherwise `-1`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uri* is `null`.</td></tr></table>

## Remarks

Finds the index of the part matching the specified URI, if it exists.

If the URI scheme is `"cid"`, then matching is performed based on the Content-Id header values, otherwise the Content-Location headers are used. If the provided URI is absolute and a child part's Content-Location is relative, then then the child part's Content-Location URI will be combined with the value of its Content-Base header, if available, otherwise it will be combined with the multipart/related part's Content-Base header in order to produce an absolute URI that can be compared with the provided absolute URI.


## See Also


#### Reference
<a href="T_MimeKit_MultipartRelated">MultipartRelated Class</a><br /><a href="Overload_MimeKit_MultipartRelated_IndexOf">IndexOf Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />