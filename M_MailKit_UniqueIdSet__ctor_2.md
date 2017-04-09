# UniqueIdSet Constructor (IEnumerable(UniqueId), SortOrder)
 

Initializes a new instance of the <a href="T_MailKit_UniqueIdSet">UniqueIdSet</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public UniqueIdSet(
	IEnumerable<UniqueId> uids,
	SortOrder order = SortOrder.None
)
```


#### Parameters
&nbsp;<dl><dt>uids</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MailKit_UniqueId">UniqueId</a>)<br />An initial set of unique ids.</dd><dt>order (Optional)</dt><dd>Type: <a href="T_MailKit_Search_SortOrder">MailKit.Search.SortOrder</a><br />The sorting order to use for the unique identifiers.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*order* is invalid.</td></tr></table>

## Remarks
Creates a new set of unique identifier set containing the specified uids.

## See Also


#### Reference
<a href="T_MailKit_UniqueIdSet">UniqueIdSet Class</a><br /><a href="Overload_MailKit_UniqueIdSet__ctor">UniqueIdSet Overload</a><br /><a href="N_MailKit">MailKit Namespace</a><br />