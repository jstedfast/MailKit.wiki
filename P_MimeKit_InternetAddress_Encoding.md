# InternetAddress.Encoding Property 
 

Gets or sets the character encoding to use when encoding the name of the address.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Encoding Encoding { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a><br />The character encoding.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* is `null`.</td></tr></table>

## Remarks
The character encoding is used to convert the <a href="P_MimeKit_InternetAddress_Name">Name</a> property, if it is set, to a stream of bytes when encoding the internet address for transport.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />