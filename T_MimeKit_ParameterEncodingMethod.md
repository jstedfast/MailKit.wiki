# ParameterEncodingMethod Enumeration
 

The method to use for encoding Content-Type and Content-Disposition parameter values.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public enum ParameterEncodingMethod
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MimeKit.ParameterEncodingMethod.Default">**Default**</td><td>0</td><td>Use the default encoding method set on the <a href="T_MimeKit_FormatOptions">FormatOptions</a>.</td></tr><tr><td /><td target="F:MimeKit.ParameterEncodingMethod.Rfc2231">**Rfc2231**</td><td>1</td><td>Use the encoding method described in rfc2231.</td></tr><tr><td /><td target="F:MimeKit.ParameterEncodingMethod.Rfc2047">**Rfc2047**</td><td>2</td><td>Use the encoding method described in rfc2047 (for compatibility with older, non-rfc-compliant email clients).</td></tr></table>

## Remarks
The MIME specifications specify that the proper method for encoding Content-Type and Content-Disposition parameter values is the method described in <a href="https://tools.ietf.org/html/rfc2231">rfc2231</a>. However, it is common for some older email clients to improperly encode using the method described in <a href="https://tools.ietf.org/html/rfc2047">rfc2047</a> instead.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />