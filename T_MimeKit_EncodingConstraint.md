# EncodingConstraint Enumeration
 

A content encoding constraint.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum EncodingConstraint
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.EncodingConstraint.None">**None**</td><td>0</td><td>There are no encoding constraints, the content may contain any byte.</td></tr><tr><td /><td target="F:MimeKit.EncodingConstraint.EightBit">**EightBit**</td><td>1</td><td>The content may contain bytes with the high bit set, but must not contain any zero-bytes.</td></tr><tr><td /><td target="F:MimeKit.EncodingConstraint.SevenBit">**SevenBit**</td><td>2</td><td>The content may only contain bytes within the 7-bit ASCII range.</td></tr></table>

## Remarks
Not all message transports support binary or 8-bit data, so it becomes necessary to constrain the content encoding to a subset of the possible Content-Transfer-Encoding values.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />