# AttachmentCollection.Add Method (String, Byte[])
 

Add the specified attachment.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Add(
	string fileName,
	byte[] data
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the file.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The file data to attach.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The newly added attachment <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*fileName* is `null`.

-or-

*data* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The specified file path is empty.</td></tr></table>

## Remarks

Adds the data as an attachment, using the specified file name for deducing the mime-type by extension and for setting the Content-Location.


## See Also


#### Reference
<a href="T_MimeKit_AttachmentCollection">AttachmentCollection Class</a><br /><a href="Overload_MimeKit_AttachmentCollection_Add">Add Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />