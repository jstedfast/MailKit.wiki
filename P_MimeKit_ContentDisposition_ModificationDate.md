# ContentDisposition.ModificationDate Property 
 

Gets or sets the modification-date parameter.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Nullable<DateTimeOffset> ModificationDate { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />The modification date.

## Remarks
Refers to the date and time that the content file was last modified on the originating system. This parameter serves little purpose and is typically not used by mail clients.

## See Also


#### Reference
<a href="T_MimeKit_ContentDisposition">ContentDisposition Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />