# MimeMessage&nbsp;Explicit Conversion (MailMessage to MimeMessage)
 

Explicit cast to convert a <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a> to a <a href="T_MimeKit_MimeMessage">MimeMessage</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static explicit operator MimeMessage (
	MailMessage message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">System.Net.Mail.MailMessage</a><br />The message.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeMessage">MimeMessage</a><br />The equivalent <a href="T_MimeKit_MimeMessage">MimeMessage</a>.

## Remarks
Allows creation of messages using Microsoft's System.Net.Mail APIs.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />