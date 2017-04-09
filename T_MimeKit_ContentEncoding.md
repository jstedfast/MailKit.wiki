# ContentEncoding Enumeration
 

An enumeration of all supported content transfer encodings. .

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum ContentEncoding
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.ContentEncoding.Default">**Default**</td><td>0</td><td>The default encoding (aka no encoding at all).</td></tr><tr><td /><td target="F:MimeKit.ContentEncoding.SevenBit">**SevenBit**</td><td>1</td><td>The 7bit content transfer encoding.</td></tr><tr><td /><td target="F:MimeKit.ContentEncoding.EightBit">**EightBit**</td><td>2</td><td>The 8bit content transfer encoding.</td></tr><tr><td /><td target="F:MimeKit.ContentEncoding.Binary">**Binary**</td><td>3</td><td>The binary content transfer encoding.</td></tr><tr><td /><td target="F:MimeKit.ContentEncoding.Base64">**Base64**</td><td>4</td><td>The base64 content transfer encoding. .</td></tr><tr><td /><td target="F:MimeKit.ContentEncoding.QuotedPrintable">**QuotedPrintable**</td><td>5</td><td>The quoted printable content transfer encoding. .</td></tr><tr><td /><td target="F:MimeKit.ContentEncoding.UUEncode">**UUEncode**</td><td>6</td><td>The uuencode content transfer encoding. .</td></tr></table>

## Remarks
Some older mail software is unable to properly deal with data outside of the ASCII range, so it is sometimes necessary to encode the content of MIME entities.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br /><a href="P_MimeKit_MimePart_ContentTransferEncoding">MimePart.ContentTransferEncoding</a><br />