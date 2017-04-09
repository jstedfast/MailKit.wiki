# InternetAddressList.AddRange Method 
 

Adds a collection of addresses.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public void AddRange(
	IEnumerable<InternetAddress> addresses
)
```


#### Parameters
&nbsp;<dl><dt>addresses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_InternetAddress">InternetAddress</a>)<br />A colelction of addresses.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*addresses* is `null`.</td></tr></table>

## Remarks
Adds a range of addresses to the end of the address list.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />