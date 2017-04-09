# DomainList.ToString Method 
 

Returns a string representation of the list of domains.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public override string ToString()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string representing the <a href="T_MimeKit_DomainList">DomainList</a>.

## Remarks

Each non-empty domain string will be prepended by an '@'.

If there are multiple domains in the list, they will be separated by a comma.


## See Also


#### Reference
<a href="T_MimeKit_DomainList">DomainList Class</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />