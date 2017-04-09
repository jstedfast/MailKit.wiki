# Parameter.EncodingMethod Property 
 

Gets or sets the parameter encoding method to use.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public ParameterEncodingMethod EncodingMethod { get; set; }
```


#### Property Value
Type: <a href="T_MimeKit_ParameterEncodingMethod">ParameterEncodingMethod</a><br />The encoding method.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*value* is not a valid value.</td></tr></table>

## Remarks

Gets or sets the parameter encoding method to use.

The MIME specifications specify that the proper method for encoding Content-Type and Content-Disposition parameter values is the method described in <a href="https://tools.ietf.org/html/rfc2231">rfc2231</a>. However, it is common for some older email clients to improperly encode using the method described in <a href="https://tools.ietf.org/html/rfc2047">rfc2047</a> instead.

If set to <a href="T_MimeKit_ParameterEncodingMethod">Default</a>, the encoding method used will default to the value set on the <a href="T_MimeKit_FormatOptions">FormatOptions</a>.


## See Also


#### Reference
<a href="T_MimeKit_Parameter">Parameter Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />