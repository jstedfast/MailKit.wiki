# MimeMessage.CreateFromMailMessage Method 
 

Creates a new <a href="T_MimeKit_MimeMessage">MimeMessage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static MimeMessage CreateFromMailMessage(
	MailMessage message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">System.Net.Mail.MailMessage</a><br />The message.</dd></dl>

#### Return Value
Type: <a href="T_MimeKit_MimeMessage">MimeMessage</a><br />The equivalent <a href="T_MimeKit_MimeMessage">MimeMessage</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*message* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MimeKit_MimeMessage">MimeMessage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8t22a8ww" target="_blank">MailMessage</a>.

## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />