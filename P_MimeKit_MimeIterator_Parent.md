# MimeIterator.Parent Property 
 

Gets the parent of the current entity.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Parent { get; }
```


#### Property Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The parent entity.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Either <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> has not been called or <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> has moved beyond the end of the message.</td></tr></table>

## Remarks

After an iterator is created or after the <a href="M_MimeKit_MimeIterator_Reset">Reset()</a> method is called, the <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> method must be called to advance the iterator to the first entity of the message before reading the value of the Parent property; otherwise, Parent throws a <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>. Parent also throws a <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a> if the last call to <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> returned false, which indicates the end of the message.

If the current entity is the top-level entity of the message, then the parent will be `null`; otherwise the parent will be either be a <a href="T_MimeKit_MessagePart">MessagePart</a> or a <a href="T_MimeKit_Multipart">Multipart</a>.


## See Also


#### Reference
<a href="T_MimeKit_MimeIterator">MimeIterator Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />