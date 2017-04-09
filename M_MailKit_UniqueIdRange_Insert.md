# UniqueIdRange.Insert Method 
 

Inserts the specified unique identifier at the given index.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void Insert(
	int index,
	UniqueId uid
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index to insert the unique id.</dd><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique id.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/8zsfbxz8" target="_blank">IList(T).Insert(Int32, T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The list does not support inserting items.</td></tr></table>

## Remarks
Inserts the unique identifier at the specified index in the range.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdRange">UniqueIdRange Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />