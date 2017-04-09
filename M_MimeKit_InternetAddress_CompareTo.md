# InternetAddress.CompareTo Method 
 

Compares two internet addresses.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	InternetAddress other
)
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a><br />The internet address to compare to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The sort order of the current internet address compared to the other internet address.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*other* is `null`.</td></tr></table>

## Remarks
Compares two internet addresses for the purpose of sorting.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />