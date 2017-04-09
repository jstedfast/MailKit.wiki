# MimeUtils.TryParseVersion Method (String, Version)
 

**Note: This API is now obsolete.**

Tries to parse a version from a header such as Mime-Version.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use TryParse (string text, out Version version) instead.")]
public static bool TryParseVersion(
	string text,
	out Version version
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to parse.</dd><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hdxyt63s" target="_blank">System.Version</a><br />The parsed version.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the version was successfully parsed, `false` otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Parses a MIME version string from the specified text.

## See Also


#### Reference
<a href="T_MimeKit_Utils_MimeUtils">MimeUtils Class</a><br /><a href="Overload_MimeKit_Utils_MimeUtils_TryParseVersion">TryParseVersion Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />