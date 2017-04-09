# NullProtocolLogger.LogClient Method 
 

Logs a sequence of bytes sent by the client.

**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void LogClient(
	byte[] buffer,
	int offset,
	int count
)
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer to log.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset of the first byte to log.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to log.</dd></dl>

#### Implements
<a href="M_MailKit_IProtocolLogger_LogClient">IProtocolLogger.LogClient(Byte[], Int32, Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* is `null`.</td></tr></table>

## Remarks
This method does nothing.

## See Also


#### Reference
<a href="T_MailKit_NullProtocolLogger">NullProtocolLogger Class</a><br /><a href="N_MailKit">MailKit Namespace</a><br />