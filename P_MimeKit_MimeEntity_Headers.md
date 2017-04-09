# MimeEntity.Headers Property 
 

Gets the list of headers.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HeaderList Headers { get; }
```


#### Property Value
Type: <a href="T_MimeKit_HeaderList">HeaderList</a><br />The list of headers.

## Remarks
Represents the list of headers for a MIME part. Typically, the headers of a MIME part will be various Content-* headers such as Content-Type or Content-Disposition, but may include just about anything.

## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />