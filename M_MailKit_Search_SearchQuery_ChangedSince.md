# SearchQuery.ChangedSince Method 
 

Match messages that have mod-sequence values greater than or equal to the specified mod-sequence value.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public static SearchQuery ChangedSince(
	ulong modseq
)
```


#### Parameters
&nbsp;<dl><dt>modseq</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The mod-sequence value.</dd></dl>

#### Return Value
Type: <a href="T_MailKit_Search_SearchQuery">SearchQuery</a><br />A <a href="T_MailKit_Search_SearchQuery">SearchQuery</a>.

## Remarks
Matches messages that have mod-sequence values greater than or equal to the specified mod-sequence value.

## See Also


#### Reference
<a href="T_MailKit_Search_SearchQuery">SearchQuery Class</a><br /><a href="N_MailKit_Search">MailKit.Search Namespace</a><br />