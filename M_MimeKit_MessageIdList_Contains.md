# MessageIdList.Contains Method 
 

Checks if the <a href="T_MimeKit_MessageIdList">MessageIdList</a> contains the specified Message-Id.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	string messageId
)
```


#### Parameters
&nbsp;<dl><dt>messageId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The Message-Id.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified Message-Id is contained; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k5cf1d56" target="_blank">ICollection(T).Contains(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*messageId* is `null`.</td></tr></table>

## Remarks
Determines whether or not the list contains the specified Message-Id.

## See Also


#### Reference
<a href="T_MimeKit_MessageIdList">MessageIdList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />