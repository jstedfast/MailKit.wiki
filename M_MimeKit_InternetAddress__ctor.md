# InternetAddress Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_InternetAddress">InternetAddress</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected InternetAddress(
	Encoding encoding,
	string name
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The character encoding to be used for encoding the name.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the mailbox or group.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*encoding* is `null`.</td></tr></table>

## Remarks
Initializes the <a href="P_MimeKit_InternetAddress_Encoding">Encoding</a> and <a href="P_MimeKit_InternetAddress_Name">Name</a> properties of the internet address.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />