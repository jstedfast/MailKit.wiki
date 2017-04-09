# InternetAddressList Constructor (IEnumerable(InternetAddress))
 

Initializes a new instance of the <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public InternetAddressList(
	IEnumerable<InternetAddress> addresses
)
```


#### Parameters
&nbsp;<dl><dt>addresses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_InternetAddress">InternetAddress</a>)<br />An initial list of addresses.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*addresses* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_InternetAddressList">InternetAddressList</a> containing the supplied addresses.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="Overload_MimeKit_InternetAddressList__ctor">InternetAddressList Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />