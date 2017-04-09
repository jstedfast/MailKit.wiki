# MimeEntity.SetHeader Method (String, String)
 

Sets the header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected void SetHeader(
	string name,
	string value
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the header.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The value of the header.</dd></dl>

## Remarks
Sets the header to the specified value without calling <a href="M_MimeKit_MimeEntity_OnHeadersChanged">OnHeadersChanged(HeaderListChangedAction, Header)</a>.

## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="Overload_MimeKit_MimeEntity_SetHeader">SetHeader Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />