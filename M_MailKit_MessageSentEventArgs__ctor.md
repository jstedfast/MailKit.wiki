# MessageSentEventArgs Constructor 
 

Initializes a new instance of the <a href="T_MailKit_MessageSentEventArgs">MessageSentEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public MessageSentEventArgs(
	MimeMessage message,
	string response
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_MimeKit_MimeMessage">MimeKit.MimeMessage</a><br />The message that was just sent.</dd><dt>response</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The response from the server.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*message* is `null`.

-or-

*response* is `null`.</td></tr></table>

## Remarks
Creates a new <a href="T_MailKit_MessageSentEventArgs">MessageSentEventArgs</a>.

## See Also


#### Reference
<a href="T_MailKit_MessageSentEventArgs">MessageSentEventArgs Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />