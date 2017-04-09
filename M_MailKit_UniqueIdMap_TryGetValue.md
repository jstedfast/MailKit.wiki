# UniqueIdMap.TryGetValue Method 
 

Tries to get the remapped unique identifier.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	UniqueId key,
	out UniqueId value
)
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier of the message in the source folder.</dd><dt>value</dt><dd>Type: <a href="T_MailKit_UniqueId">MailKit.UniqueId</a><br />The unique identifier of the message in the destination folder.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` on success; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/hh192400" target="_blank">IReadOnlyDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## Remarks
Attempts to get the remapped unique identifier.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdMap">UniqueIdMap Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />