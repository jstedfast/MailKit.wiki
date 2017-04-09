# UniqueIdRange.Add Method 
 

Adds the unique identifier to the range.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void Add(
	UniqueId uid
)
```


#### Parameters
&nbsp;<dl><dt>uid</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier to add.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The list does not support adding items.</td></tr></table>

## Remarks
Since a <a href="T_MailKit_UniqueIdRange">UniqueIdRange</a> is read-only, unique ids cannot be added to the range.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdRange">UniqueIdRange Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />