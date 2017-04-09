# ContentObject Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_ContentObject">ContentObject</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ContentObject(
	Stream stream,
	ContentEncoding encoding = ContentEncoding.Default
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The content stream.</dd><dt>encoding (Optional)</dt><dd>Type: <a href="T_MimeKit_ContentEncoding">MimeKit.ContentEncoding</a><br />The stream encoding.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>
*stream* does not support reading.

-or-

*stream* does not support seeking.</td></tr></table>

## Remarks
When creating new <a href="T_MimeKit_MimePart">MimePart</a>s, the *encoding* should typically be <a href="T_MimeKit_ContentEncoding">Default</a> unless the *stream* has already been encoded.

## See Also


#### Reference
<a href="T_MimeKit_ContentObject">ContentObject Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />