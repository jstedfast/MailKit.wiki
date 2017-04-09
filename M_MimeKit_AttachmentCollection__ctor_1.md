# AttachmentCollection Constructor (Boolean)
 

Initializes a new instance of the <a href="T_MimeKit_AttachmentCollection">AttachmentCollection</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public AttachmentCollection(
	bool linkedResources
)
```


#### Parameters
&nbsp;<dl><dt>linkedResources</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`; the attachments are treated as linked resources.</dd></dl>

## Remarks

Creates a new <a href="T_MimeKit_AttachmentCollection">AttachmentCollection</a>.

If *linkedResources* is `true`, then the attachments are treated as if they are linked to another <a href="T_MimeKit_MimePart">MimePart</a>.


## See Also


#### Reference
<a href="T_MimeKit_AttachmentCollection">AttachmentCollection Class</a><br /><a href="Overload_MimeKit_AttachmentCollection__ctor">AttachmentCollection Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />