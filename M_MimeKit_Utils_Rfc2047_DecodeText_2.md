# Rfc2047.DecodeText Method (Byte[])
 

Decodes unstructured text.

**Namespace:**&nbsp;<a href="N_MimeKit_Utils">MimeKit.Utils</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public static string DecodeText(
	byte[] text
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The text to decode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The decoded text.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*text* is `null`.</td></tr></table>

## Remarks
Decodes the unstructured text buffer using the default parser options.

## See Also


#### Reference
<a href="T_MimeKit_Utils_Rfc2047">Rfc2047 Class</a><br /><a href="Overload_MimeKit_Utils_Rfc2047_DecodeText">DecodeText Overload</a><br /><a href="N_MimeKit_Utils">MimeKit.Utils Namespace</a><br />