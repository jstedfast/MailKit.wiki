# ContentDisposition.Size Property 
 

Gets or sets the size parameter.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Nullable<long> Size { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>)<br />The size.

## Remarks
When set, the size parameter typically refers to the original size of the content on disk. This parameter is rarely used by mail clients as it serves little purpose.

## See Also


#### Reference
<a href="T_MimeKit_ContentDisposition">ContentDisposition Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />