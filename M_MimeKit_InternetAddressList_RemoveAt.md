# InternetAddressList.RemoveAt Method 
 

Removes the address at the specified index.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void RemoveAt(
	int index
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the address to remove.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/c93ab5c9" target="_blank">IList(T).RemoveAt(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is out of range.</td></tr></table>

## Remarks
Removes the address at the specified index.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />