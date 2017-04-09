# MimeIterator.MoveTo Method 
 

Advances to the entity specified by the path specifier.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool MoveTo(
	string pathSpecifier
)
```


#### Parameters
&nbsp;<dl><dt>pathSpecifier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path specifier.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if advancing to the specified entity was successful; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*pathSpecifier* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*pathSpecifier* is empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>*pathSpecifier* is in an invalid format.</td></tr></table>

## Remarks

Advances the iterator to the entity specified by the path specifier which must be in the same format as returned by <a href="P_MimeKit_MimeIterator_PathSpecifier">PathSpecifier</a>.

If the iterator has already advanced beyond the entity at the specified path, the iterator will <a href="M_MimeKit_MimeIterator_Reset">Reset()</a> and advance as normal.


## See Also


#### Reference
<a href="T_MimeKit_MimeIterator">MimeIterator Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />