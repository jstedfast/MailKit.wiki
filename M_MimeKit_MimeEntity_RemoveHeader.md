# MimeEntity.RemoveHeader Method 
 

Removes the header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
protected void RemoveHeader(
	string name
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the header.</dd></dl>

## Remarks
Removes all headers matching the specified name without calling <a href="M_MimeKit_MimeEntity_OnHeadersChanged">OnHeadersChanged(HeaderListChangedAction, Header)</a>.

## See Also


#### Reference
<a href="T_MimeKit_MimeEntity">MimeEntity Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />