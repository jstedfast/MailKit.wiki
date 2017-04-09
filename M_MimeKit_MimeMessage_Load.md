# MimeMessage.Load Method (ParserOptions, Stream, Boolean, CancellationToken)
 

Load a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the specified stream.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static MimeMessage Load(
	ParserOptions options,
	Stream stream,
	bool persistent,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream.</dd><dt>persistent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the stream is persistent; otherwise `false`.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeMessage">MimeMessage</a><br />The parsed message.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>There was an error parsing the entity.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks

Loads a <a href="T_MimeKit_MimeMessage">MimeMessage</a> from the given stream, using the specified <a href="T_MimeKit_ParserOptions">ParserOptions</a>.

If *persistent* is `true` and *stream* is seekable, then the <a href="T_MimeKit_MimeParser">MimeParser</a> will not copy the content of <a href="T_MimeKit_MimePart">MimePart</a>s into memory. Instead, it will use a <a href="T_MimeKit_IO_BoundStream">BoundStream</a> to reference a substream of *stream*. This has the potential to not only save mmeory usage, but also improve <a href="T_MimeKit_MimeParser">MimeParser</a> performance.


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="Overload_MimeKit_MimeMessage_Load">Load Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />