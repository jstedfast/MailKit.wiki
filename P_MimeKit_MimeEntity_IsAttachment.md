# MimeEntity.IsAttachment Property 
 

Gets a value indicating whether this <a href="T_MimeKit_MimePart">MimePart</a> is an attachment.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool IsAttachment { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if this <a href="T_MimeKit_MimePart">MimePart</a> is an attachment; otherwise, `false`.

## Remarks
If the Content-Disposition header is set and has a value of `"attachment"`, then this property returns `true`. Otherwise it is assumed that the <a href="T_MimeKit_MimePart">MimePart</a> is not meant to be treated as an attachment.

## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />