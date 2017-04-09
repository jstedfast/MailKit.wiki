# UniqueIdRange.Item Property 
 

Gets or sets the unique identifier at the specified index.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UniqueId this[
	int index
] { get; set; }
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index.</dd></dl>

#### Property Value
Type: <a href="T_MailKit_UniqueId">UniqueId</a><br />The unique identifier at the specified index.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ewthkb10" target="_blank">IList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The list does not support setting items.</td></tr></table>

## Remarks
Gets or sets the unique identifier at the specified index.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdRange">UniqueIdRange Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />