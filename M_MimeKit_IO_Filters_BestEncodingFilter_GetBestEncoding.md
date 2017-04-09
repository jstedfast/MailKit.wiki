# BestEncodingFilter.GetBestEncoding Method 
 

Gets the best encoding given the specified constraints.

**Namespace:**&nbsp;<a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ContentEncoding GetBestEncoding(
	EncodingConstraint constraint,
	int maxLineLength = 78
)
```


#### Parameters
&nbsp;<dl><dt>constraint</dt><dd>Type: <a href="T_MimeKit_EncodingConstraint">MimeKit.EncodingConstraint</a><br />The encoding constraint.</dd><dt>maxLineLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum allowable line length (not counting the CRLF). Must be between `60` and `998` (inclusive).</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_ContentEncoding">ContentEncoding</a><br />The best encoding.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*maxLineLength* is not between `60` and `998` (inclusive).

-or-

*constraint* is not a valid value.</td></tr></table>

## Remarks
Gets the best encoding given the specified constraints.

## See Also


#### Reference
<a href="T_MimeKit_IO_Filters_BestEncodingFilter">BestEncodingFilter Class</a><br /><a href="N_MimeKit_IO_Filters">MimeKit.IO.Filters Namespace</a><br />