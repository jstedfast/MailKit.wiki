# YEncoder Constructor 
 

Initializes a new instance of the <a href="T_MimeKit_Encodings_YEncoder">YEncoder</a> class.

**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public YEncoder(
	int maxLineLength = 128
)
```


#### Parameters
&nbsp;<dl><dt>maxLineLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The line length to use.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*maxLineLength* is not within the range of `60` to `998`.</td></tr></table>

## Remarks
Creates a new yEnc encoder.

## See Also


#### Reference
<a href="T_MimeKit_Encodings_YEncoder">YEncoder Class</a><br /><a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />