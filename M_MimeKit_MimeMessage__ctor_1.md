# MimeMessage Constructor (IEnumerable(InternetAddress), IEnumerable(InternetAddress), String, MimeEntity)
 

Initializes a new instance of the <a href="T_MimeKit_MimeMessage">MimeMessage</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public MimeMessage(
	IEnumerable<InternetAddress> from,
	IEnumerable<InternetAddress> to,
	string subject,
	MimeEntity body
)
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_InternetAddress">InternetAddress</a>)<br />The list of addresses in the From header.</dd><dt>to</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_MimeKit_InternetAddress">InternetAddress</a>)<br />The list of addresses in the To header.</dd><dt>subject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The subject of the message.</dd><dt>body</dt><dd>Type: <a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />The body of the message.</dd></dl>

## Remarks
Creates a new MIME message, specifying details at creation time.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="Overload_MimeKit_MimeMessage__ctor">MimeMessage Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />