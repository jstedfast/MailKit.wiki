# MimePart.OnHeadersChanged Method 
 

Called when the headers change in some way.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected override void OnHeadersChanged(
	HeaderListChangedAction action,
	Header header
)
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="T_MimeKit_HeaderListChangedAction">MimeKit.HeaderListChangedAction</a><br />The type of change.</dd><dt>header</dt><dd>Type: <a href="T_MimeKit_Header">MimeKit.Header</a><br />The header being added, changed or removed.</dd></dl>

## Remarks
Updates the <a href="P_MimeKit_MimePart_ContentTransferEncoding">ContentTransferEncoding</a>, <a href="P_MimeKit_MimePart_ContentDuration">ContentDuration</a>, and <a href="P_MimeKit_MimePart_ContentMd5">ContentMd5</a> properties if the corresponding headers have changed.

## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />