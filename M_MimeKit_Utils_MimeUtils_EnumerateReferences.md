# MimeUtils.EnumerateReferences Method (Byte[], Int32, Int32)
 

Enumerates the message-id references such as those that can be found in the In-Reply-To or References header.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<string> EnumerateReferences(
	byte[] buffer,
	int startIndex,
	int length
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The raw byte buffer to parse.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index into the buffer to start parsing.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the buffer to parse.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The references.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *length* do not specify a valid range in the byte array.</td></tr></table>

## Remarks
Incrementally parses Message-Ids (such as those from a References header in a MIME message) from the supplied buffer starting at the given index and spanning across the specified number of bytes.

## See Also


#### Reference
<a href="T_MimeKit_Utils_MimeUtils">MimeUtils Class</a><br /><a href="Overload_MimeKit_Utils_MimeUtils_EnumerateReferences">EnumerateReferences Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />