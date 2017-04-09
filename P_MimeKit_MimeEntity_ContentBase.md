# MimeEntity.ContentBase Property 
 

Gets or sets the base content URI.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public Uri ContentBase { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a><br />The base content URI or `null`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*value* is not an absolute URI.</td></tr></table>

## Remarks

The Content-Base header specifies the base URI for the <a href="T_MimeKit_MimeEntity">MimeEntity</a> in cases where the <a href="P_MimeKit_MimeEntity_ContentLocation">ContentLocation</a> is a relative URI.

The Content-Base URI must be an absolute URI.

For more information, see <a href="https://tools.ietf.org/html/rfc2110">rfc2110</a>.


## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />