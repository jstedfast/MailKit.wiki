# TnefPropertyReader.ReadTextValue Method 
 

Reads the raw attribute or property value as a sequence of unicode characters.

**Namespace:**&nbsp;<a href="N_MimeKit_Tnef">MimeKit.Tnef</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int ReadTextValue(
	char[] buffer,
	int offset,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />The buffer to read data into.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset into the buffer to start reading data.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of characters to read.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The total number of characters read into the buffer. This can be less than the number of characters requested if that many bytes are not currently available, or zero (0) if the end of the stream has been reached.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>
*offset* is less than zero or greater than the length of *buffer*.

-or-

The *buffer* is not large enough to contain *count* characters starting at the specified *offset*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Reads the raw attribute or property value as a sequence of unicode characters.

## See Also


#### Reference
<a href="T_MimeKit_Tnef_TnefPropertyReader">TnefPropertyReader Class</a><br /><a href="N_MimeKit_Tnef">MimeKit.Tnef Namespace</a><br />