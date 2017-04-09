# InternetAddress.Equals Method (InternetAddress)
 

Determines whether the specified <a href="T_MimeKit_InternetAddress">InternetAddress</a> is equal to the current <a href="T_MimeKit_InternetAddress">InternetAddress</a>.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract bool Equals(
	InternetAddress other
)
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a><br />The <a href="T_MimeKit_InternetAddress">InternetAddress</a> to compare with the current <a href="T_MimeKit_InternetAddress">InternetAddress</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified <a href="T_MimeKit_InternetAddress">InternetAddress</a> is equal to the current <a href="T_MimeKit_InternetAddress">InternetAddress</a>; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## Remarks
Compares two internet addresses to determine if they are identical or not.

## See Also


#### Reference
<a href="T_MimeKit_InternetAddress">InternetAddress Class</a><br /><a href="Overload_MimeKit_InternetAddress_Equals">Equals Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />