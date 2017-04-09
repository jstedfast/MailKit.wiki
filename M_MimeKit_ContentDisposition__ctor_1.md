# ContentDisposition Constructor (String)
 

Initializes a new instance of the <a href="T_MimeKit_ContentDisposition">ContentDisposition</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ContentDisposition(
	string disposition
)
```


#### Parameters
&nbsp;<dl><dt>disposition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The disposition.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*disposition* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*disposition* is not `"attachment"` or `"inline"`.</td></tr></table>

## Remarks
The disposition should either be <a href="F_MimeKit_ContentDisposition_Attachment">Attachment</a> or <a href="F_MimeKit_ContentDisposition_Inline">Inline</a>.

## See Also


#### Reference
<a href="T_MimeKit_ContentDisposition">ContentDisposition Class</a><br /><a href="Overload_MimeKit_ContentDisposition__ctor">ContentDisposition Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />