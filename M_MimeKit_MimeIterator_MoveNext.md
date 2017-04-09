# MimeIterator.MoveNext Method 
 

Advances the iterator to the next depth-first entity of the tree structure.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool MoveNext()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the iterator was successfully advanced to the next entity; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ycwa4b0c" target="_blank">IEnumerator.MoveNext()</a><br />

## Remarks
After an iterator is created or after the <a href="M_MimeKit_MimeIterator_Reset">Reset()</a> method is called, an iterator is positioned before the first entity of the message, and the first call to the MoveNext method moves the iterator to the first entity of the message. If MoveNext advances beyond the last entity of the message, MoveNext returns false. When the iterator is at this position, subsequent calls to MoveNext also return false until <a href="M_MimeKit_MimeIterator_Reset">Reset()</a> is called.

## See Also


#### Reference
<a href="T_MimeKit_MimeIterator">MimeIterator Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />