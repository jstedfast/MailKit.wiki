# MimeTypes.GetMimeType Method 
 

Gets the MIME-type of the file.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string GetMimeType(
	string fileName
)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The MIME-type.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*fileName* is `null`.</td></tr></table>

## Remarks
Gets the MIME-type of the file based on the file extension.

## See Also


#### Reference
<a href="T_MimeKit_MimeTypes">MimeTypes Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />