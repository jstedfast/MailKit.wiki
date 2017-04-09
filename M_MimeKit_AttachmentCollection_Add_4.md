# AttachmentCollection.Add Method (String, Byte[], ContentType)
 

Add the specified attachment.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Add(
	string fileName,
	byte[] data,
	ContentType contentType
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the file.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The file data.</dd><dt>contentType</dt><dd>Type: <a href="T_MimeKit_ContentType">MimeKit.ContentType</a><br />The mime-type of the file.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The newly added attachment <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*fileName* is `null`.

-or-

*data* is `null`.

-or-

*contentType* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The specified file path is empty.</td></tr></table>

## Remarks

Adds the specified data as an attachment using the supplied Content-Type.

The file name parameter is used to set the Content-Location.

For a list of known mime-types and their associated file extensions, see http://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types


## See Also


#### Reference
<a href="T_MimeKit_AttachmentCollection">AttachmentCollection Class</a><br /><a href="Overload_MimeKit_AttachmentCollection_Add">Add Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />