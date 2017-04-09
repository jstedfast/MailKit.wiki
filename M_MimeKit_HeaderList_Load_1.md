# HeaderList.Load Method (ParserOptions, String, CancellationToken)
 

Load a <a href="T_MimeKit_HeaderList">HeaderList</a> from the specified file.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static HeaderList Load(
	ParserOptions options,
	string fileName,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options.</dd><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the file to load.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_HeaderList">HeaderList</a><br />The parsed list of headers.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*fileName* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*fileName* is a zero-length string, contains only white space, or contains one or more invalid characters as defined by <a href="http://msdn2.microsoft.com/en-us/library/94t917yh" target="_blank">InvalidPathChars</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a></td><td>*fileName* is an invalid file path.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>The specified file path could not be found.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/f2y9aa54" target="_blank">UnauthorizedAccessException</a></td><td>The user does not have access to read the specified file.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>There was an error parsing the headers.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Loads a <a href="T_MimeKit_HeaderList">HeaderList</a> from the file at the give file path, using the specified <a href="T_MimeKit_ParserOptions">ParserOptions</a>.

## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_Load">Load Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />