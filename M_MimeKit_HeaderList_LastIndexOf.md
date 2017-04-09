# HeaderList.LastIndexOf Method (HeaderId)
 

Gets the last index of the requested header, if it exists.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int LastIndexOf(
	HeaderId id
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_MimeKit_HeaderId">MimeKit.HeaderId</a><br />The header id.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The last index of the requested header; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />-1.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*id* is not a valid <a href="T_MimeKit_HeaderId">HeaderId</a>.</td></tr></table>

## Remarks
Finds the last index of the specified header, if it exists.

## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_LastIndexOf">LastIndexOf Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />