# SearchOptions Enumeration
 

Advanced search options.

**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum SearchOptions
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Search.SearchOptions.None">**None**</td><td>0</td><td>No options specified.</td></tr><tr><td /><td target="F:MailKit.Search.SearchOptions.All">**All**</td><td>1</td><td>Returns all of the matching unique identifiers.</td></tr><tr><td /><td target="F:MailKit.Search.SearchOptions.Count">**Count**</td><td>2</td><td>Returns the number of messages that match the search query.</td></tr><tr><td /><td target="F:MailKit.Search.SearchOptions.Min">**Min**</td><td>4</td><td>Returns the minimum unique identifier of the messages that match the search query.</td></tr><tr><td /><td target="F:MailKit.Search.SearchOptions.Max">**Max**</td><td>8</td><td>Returns the maximum unique identifier of the messages that match the search query.</td></tr><tr><td /><td target="F:MailKit.Search.SearchOptions.Relevancy">**Relevancy**</td><td>16</td><td>Returns the relevancy scores of the messages that match the query. Can only be used when using FUZZY search.</td></tr></table>

## Remarks
Advanced search options.

## See Also


#### Reference
<a href="N_MailKit_Search">MailKit.Search Namespace</a><br />