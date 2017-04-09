# InternetAddressList.CompareTo Method 
 

Compares two internet address lists.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	InternetAddressList other
)
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_MimeKit_InternetAddressList">MimeKit.InternetAddressList</a><br />The internet address list to compare to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The sort order of the current internet address list compared to the other internet address list.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*other* is `null`.</td></tr></table>

## Remarks
Compares two internet address lists for the purpose of sorting.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />