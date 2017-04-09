# MimePart.ContentDuration Property 
 

Gets or sets the duration of the content if available.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Nullable<int> ContentDuration { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The duration of the content.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*value* is negative.</td></tr></table>

## Remarks

The Content-Duration header specifies duration of timed media, such as audio or video, in seconds.


## See Also


#### Reference
<a href="T_MimeKit_MimePart">MimePart Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />