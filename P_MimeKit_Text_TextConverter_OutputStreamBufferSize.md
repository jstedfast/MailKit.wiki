# TextConverter.OutputStreamBufferSize Property 
 

Get or set the size of the output stream buffer.

**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public int OutputStreamBufferSize { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The size of the output stream buffer.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*value* is less than or equal to `0`.</td></tr></table>

## Remarks
Gets or sets the size of the output stream buffer.

## See Also


#### Reference
<a href="T_MimeKit_Text_TextConverter">TextConverter Class</a><br /><a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />