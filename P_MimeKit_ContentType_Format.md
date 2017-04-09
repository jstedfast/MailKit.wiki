# ContentType.Format Property 
 

Gets or sets the format parameter.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string Format { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The charset.

## Remarks
The format parameter is typically use with text/plain <a href="T_MimeKit_MimePart">MimePart</a> entities and will either have a value of `"fixed"` or `"flowed"`.

## See Also


#### Reference
<a href="T_MimeKit_ContentType">ContentType Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />