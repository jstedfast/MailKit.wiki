# NewLineFormat Enumeration
 

A New-Line format.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum NewLineFormat
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.NewLineFormat.Unix">**Unix**</td><td>0</td><td>The Unix New-Line format (`"\n"`).</td></tr><tr><td /><td target="F:MimeKit.NewLineFormat.Dos">**Dos**</td><td>1</td><td>The DOS New-Line format (`"\r\n"`).</td></tr></table>

## Remarks
There are two commonly used line-endings used by modern Operating Systems. Unix-based systems such as Linux and Mac OS use a single character (`'\n'` aka LF) to represent the end of line where-as Windows (or DOS) uses a sequence of two characters (`"\r\n"` aka CRLF). Most text-based network protocols such as SMTP, POP3, and IMAP use the CRLF sequence as well.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />