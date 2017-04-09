# SearchQuery.GMailThreadId Method 
 

Match messages belonging to the specified GMail thread.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static NumericSearchQuery GMailThreadId(
	ulong thread
)
```


#### Parameters
&nbsp;<dl><dt>thread</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The GMail thread.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_NumericSearchQuery">NumericSearchQuery</a><br />A <a href="T_MailKit_Search_NumericSearchQuery">NumericSearchQuery</a>.

## Remarks
This search term can only be used with GMail.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />