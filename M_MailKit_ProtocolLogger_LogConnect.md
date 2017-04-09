# ProtocolLogger.LogConnect Method 
 

Logs a connection to the specified URI.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void LogConnect(
	Uri uri
)
```


#### Parameters
&nbsp;<dl><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />The URI.</dd></dl>

#### Implements
<a href="M_MailKit_IProtocolLogger_LogConnect">IProtocolLogger.LogConnect(Uri)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*uri* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The logger has been disposed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr></table>

## Remarks
Logs a connection to the specified URI.

## See Also


#### Reference
<a href="T_MailKit_ProtocolLogger">ProtocolLogger Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />