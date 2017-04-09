# FormatOptions.HiddenHeaders Property 
 

Gets the message headers that should be hidden.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public HashSet<HeaderId> HiddenHeaders { get; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(<a href="T_MimeKit_HeaderId">HeaderId</a>)<br />The message headers.

## Remarks

Specifies the set of headers that should be removed when writing a <a href="T_MimeKit_MimeMessage">MimeMessage</a> to a stream.

This is primarily meant for the purposes of removing Bcc and Resent-Bcc headers when sending via a transport such as SMTP.


## See Also


#### Reference
<a href="T_MimeKit_FormatOptions">FormatOptions Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />