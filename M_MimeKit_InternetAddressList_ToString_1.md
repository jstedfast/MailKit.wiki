# InternetAddressList.ToString Method (FormatOptions, Boolean)
 

Returns a string representation of the email addresses in the <a href="T_MimeKit_InternetAddressList">InternetAddressList</a>, optionally encoding them for transport.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string ToString(
	FormatOptions options,
	bool encode
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>encode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true`, each <a href="T_MimeKit_InternetAddress">InternetAddress</a> in the list will be encoded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string representing the <a href="T_MimeKit_InternetAddressList">InternetAddressList</a>.

## Remarks

If *encode* is `true`, each address in the list will be encoded according to the rules defined in rfc2047.

If there are multiple addresses in the list, they will be separated by a comma.


## See Also


#### Reference
<a href="T_MimeKit_InternetAddressList">InternetAddressList Class</a><br /><a href="Overload_MimeKit_InternetAddressList_ToString">ToString Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />