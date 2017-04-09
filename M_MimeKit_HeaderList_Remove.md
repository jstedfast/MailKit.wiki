# HeaderList.Remove Method (Header)
 

Removes the specified header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	Header header
)
```


#### Parameters
&nbsp;<dl><dt>header</dt><dd>Type: <a href="T_MimeKit_Header">MimeKit.Header</a><br />The header.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified header was removed; otherwise `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bye7h94w" target="_blank">ICollection(T).Remove(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*header* is `null`.</td></tr></table>

## Remarks
Removes the specified header from the list if it exists.

## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_Remove">Remove Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />