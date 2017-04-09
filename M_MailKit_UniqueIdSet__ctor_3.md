# UniqueIdSet Constructor (IEnumerable(UniqueId), Boolean)
 

**Note: This API is now obsolete.**

Initializes a new instance of the <a href="T_MailKit_UniqueIdSet">UniqueIdSet</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use UniqueIdSet (IEnumerable<UniqueId>, SortOrder) instead.")]
public UniqueIdSet(
	IEnumerable<UniqueId> uids,
	bool sort
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />An initial set of unique ids.</dd><dt>sort</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` if unique identifiers should be sorted; otherwise, `false`.</dd></dl>

## Remarks
Creates a new set of unique identifier set containing the specified uids.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdSet">UniqueIdSet Class</a><br /><a href="Overload_MailKit_UniqueIdSet__ctor">UniqueIdSet Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />