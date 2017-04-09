# HeaderList.Remove Method (String)
 

Removes the first occurance of the specified header field.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	string field
)
```


#### Parameters
&nbsp;<dl><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the header field.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the first occurance of the specified header was removed; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*field* is `null`.</td></tr></table>

## Remarks
Removes the first occurance of the specified header field, if any exist.

## See Also


#### Reference
<a href="T_MimeKit_HeaderList">HeaderList Class</a><br /><a href="Overload_MimeKit_HeaderList_Remove">Remove Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />