# MimeIterator.Current Property 
 

Gets the current entity.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeEntity Current { get; }
```


#### Property Value
Type: <a href="T_MimeKit_MimeEntity">MimeEntity</a><br />The current entity.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/58e146b7" target="_blank">IEnumerator(T).Current</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Either <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> has not been called or <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> has moved beyond the end of the message.</td></tr></table>

## Remarks
After an iterator is created or after the <a href="M_MimeKit_MimeIterator_Reset">Reset()</a> method is called, the <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> method must be called to advance the iterator to the first entity of the message before reading the value of the Current property; otherwise, Current throws a <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>. Current also throws a <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a> if the last call to <a href="M_MimeKit_MimeIterator_MoveNext">MoveNext()</a> returned false, which indicates the end of the message.

## See Also


#### Reference
<a href="T_MimeKit_MimeIterator">MimeIterator Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />