# MailSpool.GetEnumerator Method 
 

Gets an enumerator for the messages in the folder.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public abstract IEnumerator<MimeMessage> GetEnumerator()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a>(<a href="T_MimeKit_MimeMessage">MimeMessage</a>)<br />The enumerator.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_blank">IEnumerable(T).GetEnumerator()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_MailSpool">MailSpool</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_MailSpool">MailSpool</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_MailSpool">MailSpool</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_CommandException">CommandException</a></td><td>A POP3 command failed.</td></tr><tr><td><a href="T_MailKit_ProtocolException">ProtocolException</a></td><td>A protocol error occurred.</td></tr></table>

## Remarks
Gets an enumerator for the messages in the folder.

## See Also


#### Reference
<a href="T_MailKit_MailSpool">MailSpool Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />