# InternetAddressList.IndexOf Method 
 

Gets the index of the specified address.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int IndexOf(
	InternetAddress address
)
```


#### Parameters
&nbsp;<dl><dt>address</dt><dd>Type: <a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a><br />The address to get the index of.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the specified address if found; otherwise `-1`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/3w0148af" target="_blank">IList(T).IndexOf(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*address* is `null`.</td></tr></table>

## Remarks
Finds the index of the specified address, if it exists.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />