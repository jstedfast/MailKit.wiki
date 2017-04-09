# MimeUtils.TryParseVersion Method (Byte[], Int32, Int32, Version)
 

**Note: This API is now obsolete.**

Tries to parse a version from a header such as Mime-Version.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use TryParse (byte[] buffer, int startIndex, int length, out Version version) instead.")]
public static bool TryParseVersion(
	byte[] buffer,
	int startIndex,
	int length,
	out Version version
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The raw byte buffer to parse.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index into the buffer to start parsing.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the buffer to parse.</dd><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hdxyt63s" target="_blank">System.Version</a><br />The parsed version.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the version was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* and *length* do not specify a valid range in the byte array.</td></tr></table>

## Remarks
Parses a MIME version string from the supplied buffer starting at the given index and spanning across the specified number of bytes.

## See Also


#### Reference
<a href="T_MimeKit_Utils_MimeUtils">MimeUtils Class</a><br /><a href="Overload_MimeKit_Utils_MimeUtils_TryParseVersion">TryParseVersion Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />