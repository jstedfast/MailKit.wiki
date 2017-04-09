# InternetAddressList.CopyTo Method 
 

Copies all of the addresses in the <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> to the specified array.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	InternetAddress[] array,
	int arrayIndex
)
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a>[]<br />The array to copy the addresses to.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index into the array.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*arrayIndex* is out of range.</td></tr></table>

## Remarks
Copies all of the addresses within the <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> into the array, starting at the specified array index.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />