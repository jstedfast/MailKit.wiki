# MessagePart Constructor (String)
 

Initializes a new instance of the <a href="T_MimeKit_MessagePart">MessagePart</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MessagePart(
	string subtype
)
```


#### Parameters
&nbsp;<dl><dt>subtype</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message subtype.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*subtype* is `null`.</td></tr></table>

## Remarks
Creates a new MIME message entity with the specified subtype.

## See Also


#### Reference
<a href="T_MimeKit_MessagePart">MessagePart Class</a><br /><a href="Overload_MimeKit_MessagePart__ctor">MessagePart Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />