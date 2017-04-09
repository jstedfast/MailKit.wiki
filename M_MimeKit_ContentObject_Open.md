# ContentObject.Open Method 
 

Opens the decoded content stream.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Stream Open()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />The decoded content stream.

#### Implements
<a href="M_MimeKit_IContentObject_Open">IContentObject.Open()</a><br />

## Remarks
Provides a means of reading the decoded content without having to first write it to another stream using <a href="M_MimeKit_ContentObject_DecodeTo">DecodeTo(Stream, CancellationToken)</a>.

## See Also


#### Reference
<a href="T_MimeKit_ContentObject">ContentObject Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />