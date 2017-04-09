# ContentObject.WriteTo Method 
 

Copies the content stream to the specified output stream.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void WriteTo(
	Stream stream,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The output stream.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A cancellation token.</dd></dl>

#### Implements
<a href="M_MimeKit_IContentObject_WriteTo">IContentObject.WriteTo(Stream, CancellationToken)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*stream* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks

This is equivalent to simply using <a href="http://msdn2.microsoft.com/en-us/library/dd782932" target="_blank">CopyTo(Stream)</a> to copy the content stream to the output stream except that this method is cancellable.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>If you want the decoded content, use <a href="M_MimeKit_ContentObject_DecodeTo">DecodeTo(Stream, CancellationToken)</a> instead.</td></tr></table>

## See Also


#### Reference
<a href="T_MimeKit_ContentObject">ContentObject Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />