# UniqueIdMap.Item Property 
 

Gets the remapped unique identifier.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UniqueId this[
	UniqueId index
] { get; }
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier of the message in the source folder.</dd></dl>

#### Property Value
Type: <a href="T_MailKit_UniqueId">UniqueId</a>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh136396" target="_blank">IReadOnlyDictionary(TKey, TValue).Item(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr></table>

## Remarks
Gets the remapped unique identifier.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdMap">UniqueIdMap Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />