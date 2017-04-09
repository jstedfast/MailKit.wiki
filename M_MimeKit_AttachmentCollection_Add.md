# AttachmentCollection.Add Method (MimeEntity)
 

Add the specified attachment.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Add(
	MimeEntity attachment
)
```


#### Parameters
&nbsp;<dl><dt>attachment</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The attachment.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*attachment* is `null`.</td></tr></table>

## Remarks
Adds the specified <a href="T_MimeKit_MimePart">MimePart</a> as an attachment.

## See Also


#### Reference
<a href="T_MimeKit_AttachmentCollection">AttachmentCollection Class</a><br /><a href="Overload_MimeKit_AttachmentCollection_Add">Add Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />