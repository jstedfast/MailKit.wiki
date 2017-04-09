# FolderNamespaceCollection.Remove Method 
 

Removes the first occurance of the specified namespace.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public bool Remove(
	FolderNamespace namespace
)
```


#### Parameters
&nbsp;<dl><dt>namespace</dt><dd>Type: <a href="T_MailKit_FolderNamespace">MailKit.FolderNamespace</a><br />The namespace.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the frst occurance of the specified namespace was removed; otherwise 

#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*namespace* is `null`.</td></tr></table>

## Remarks
Removes the first occurance of the specified namespace.

## See Also


#### Reference
<a href="T_MailKit_FolderNamespaceCollection">FolderNamespaceCollection Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />