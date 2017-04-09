# FormatOptions.International Property 
 

Gets or sets whether the new "Internationalized Email" formatting standards should be used.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool International { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the new internationalized formatting should be used; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td><a href="F_MimeKit_FormatOptions_Default">Default</a> cannot be changed.</td></tr></table>

## Remarks

The new "Internationalized Email" format is defined by <a href="https://tools.ietf.org/html/rfc6530">rfc6530</a> and <a href="https://tools.ietf.org/html/rfc6532">rfc6532</a>.

This feature should only be used when formatting messages meant to be sent via SMTP using the SMTPUTF8 extension (<a href="https://tools.ietf.org/html/rfc6531">rfc6531</a>) or when appending messages to an IMAP folder via UTF8 APPEND (<a href="https://tools.ietf.org/html/rfc6855">rfc6855</a>).


## See Also


#### Reference
<a href="T_MimeKit_FormatOptions">FormatOptions Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />