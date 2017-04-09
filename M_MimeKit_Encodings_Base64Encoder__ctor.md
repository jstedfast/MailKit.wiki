# Base64Encoder Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_Encodings_Base64Encoder">Base64Encoder</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Base64Encoder(
	int maxLineLength = 72
)
```


#### Parameters
&nbsp;<dl><dt>maxLineLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of octets allowed per line (not counting the CRLF). Must be between `60` and `998` (inclusive).</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*maxLineLength* is not between `60` and `998` (inclusive).</td></tr></table>

## Remarks
Creates a new base64 encoder.

## See Also


#### Reference
<a href="T_MimeKit_Encodings_Base64Encoder">Base64Encoder Class</a><br /><a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />