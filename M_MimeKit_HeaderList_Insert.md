# HeaderList.Insert Method (Int32, Header)
 

Inserts the specified header at the given index.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void Insert(
	int index,
	Header header
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index to insert the header.</dd><dt>header</dt><dd>Type: <a href="T_MimeKit_Header">MimeKit.Header</a><br />The header.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/8zsfbxz8" target="_blank">IList(T).Insert(Int32, T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*header* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr></table>

## Remarks
Inserts the header at the specified index in the list.

## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_Insert">Insert Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />