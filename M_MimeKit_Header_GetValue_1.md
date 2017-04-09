# Header.GetValue Method (Encoding)
 

Gets the header value using the specified character encoding.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public string GetValue(
	Encoding encoding
)
```


#### Parameters
&nbsp;<dl><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />The character encoding to use as a fallback.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The value.

## Remarks

If the raw header value does not properly encode non-ASCII text, the decoder will fall back to a default charset encoding. Sometimes, however, this default charset fallback is wrong and the mail client may wish to override that default charset on a per-header basis.

By using this method, the client is able to override the fallback charset on a per-header basis.


## See Also


#### Reference
<a href="T_MimeKit_Header">Header Class</a><br /><a href="Overload_MimeKit_Header_GetValue">GetValue Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />