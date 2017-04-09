# MimeParser Constructor (ParserOptions, Stream, MimeFormat, Boolean)
 

Initializes a new instance of the <a href="T_MimeKit_MimeParser">MimeParser</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeParser(
	ParserOptions options,
	Stream stream,
	MimeFormat format,
	bool persistent = false
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_ParserOptions">MimeKit.ParserOptions</a><br />The parser options.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream to parse.</dd><dt>format</dt><dd>Type: <a href="T_MimeKit_MimeFormat">MimeKit.MimeFormat</a><br />The format of the stream.</dd><dt>persistent (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if the stream is persistent; otherwise `false`.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*stream* is `null`.</td></tr></table>

## Remarks

Creates a new <a href="T_MimeKit_MimeParser">MimeParser</a> that will parse the specified stream.

If *persistent* is `true` and *stream* is seekable, then the <a href="T_MimeKit_MimeParser">MimeParser</a> will not copy the content of <a href="T_MimeKit_MimePart">MimePart</a>s into memory. Instead, it will use a <a href="T_MimeKit_IO_BoundStream">BoundStream</a> to reference a substream of *stream*. This has the potential to not only save memory usage, but also improve <a href="T_MimeKit_MimeParser">MimeParser</a> performance.

It should be noted, however, that disposing *stream* will make it impossible for <a href="T_MimeKit_ContentObject">ContentObject</a> to read the content.


## See Also


#### Reference
<a href="T_MimeKit_MimeParser">MimeParser Class</a><br /><a href="Overload_MimeKit_MimeParser__ctor">MimeParser Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />