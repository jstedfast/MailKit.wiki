# MessageIdList.Add Method 
 

Add the specified Message-Id.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Add(
	string messageId
)
```


#### Parameters
&nbsp;<dl><dt>messageId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The Message-Id.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*messageId* is `null`.</td></tr></table>

## Remarks
Adds the specified Message-Id to the end of the list.

## See Also


#### Reference
<a href="T_MimeKit_MessageIdList">MessageIdList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />