# MimePart.GetBestEncoding Method (EncodingConstraint, Int32, CancellationToken)
 

Calculates the most efficient content encoding given the specified constraint.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ContentEncoding GetBestEncoding(
	EncodingConstraint constraint,
	int maxLineLength,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>constraint</dt><dd>Type: <a href="T_MimeKit_EncodingConstraint">MimeKit.EncodingConstraint</a><br />The encoding constraint.</dd><dt>maxLineLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum allowable length for a line (not counting the CRLF). Must be between `72` and `998` (inclusive).</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_ContentEncoding">ContentEncoding</a><br />The most efficient content encoding.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*maxLineLength* is not between `72` and `998` (inclusive).

-or-

*constraint* is not a valid value.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
If no <a href="P_MimeKit_MimePart_ContentObject">ContentObject</a> is set, <a href="T_MimeKit_ContentEncoding">SevenBit</a> will be returned.

## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="Overload_MimeKit_MimePart_GetBestEncoding">GetBestEncoding Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />