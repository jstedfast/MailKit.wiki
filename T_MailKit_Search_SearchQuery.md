# SearchQuery Class
 

A specialized query for searching messages in a <a href="T_MailKit_IMailFolder">IMailFolder</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.Search.SearchQuery<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class SearchQuery
```

The SearchQuery type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Search_SearchQuery__ctor">SearchQuery()</a></td><td>
Initializes a new instance of the SearchQuery class.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Search_SearchQuery__ctor_1">SearchQuery(SearchTerm)</a></td><td>
Initializes a new instance of the SearchQuery class.</td></tr></table>&nbsp;
<a href="#searchquery-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Search_SearchQuery_Term">Term</a></td><td>
Get the search term used by the search query.</td></tr></table>&nbsp;
<a href="#searchquery-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Search_SearchQuery_And">And(SearchQuery)</a></td><td>
Create a conditional AND operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_And_1">And(SearchQuery, SearchQuery)</a></td><td>
Create a conditional AND operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_BccContains">BccContains</a></td><td>
Match messages where the Bcc header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_BodyContains">BodyContains</a></td><td>
Match messages where the message body contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_CcContains">CcContains</a></td><td>
Match messages where the Cc header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_ChangedSince">ChangedSince</a></td><td>
Match messages that have mod-sequence values greater than or equal to the specified mod-sequence value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_DeliveredAfter">DeliveredAfter</a></td><td>
Match messages that were delivered after the specified date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_DeliveredBefore">DeliveredBefore</a></td><td>
Match messages that were delivered before the specified date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_DeliveredOn">DeliveredOn</a></td><td>
Match messages that were delivered on the specified date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_DoesNotHaveCustomFlag">DoesNotHaveCustomFlag</a></td><td>
Match messages that do not have the specified custom flag set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_DoesNotHaveCustomFlags">DoesNotHaveCustomFlags</a></td><td>
Match messages that do not have the specified custom flags set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_DoesNotHaveFlags">DoesNotHaveFlags</a></td><td>
Match messages that do not have the specified flags set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_Filter">Filter</a></td><td>
Match messages using a saved search filter.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_FromContains">FromContains</a></td><td>
Match messages where the From header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_Fuzzy">Fuzzy</a></td><td>
Apply a fuzzy matching algorithm to the specified expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_GMailMessageId">GMailMessageId</a></td><td>
Match messages that have the specified GMail message identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_GMailRawSearch">GMailRawSearch</a></td><td>
Match messages using the GMail search expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_GMailThreadId">GMailThreadId</a></td><td>
Match messages belonging to the specified GMail thread.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_HasCustomFlag">HasCustomFlag</a></td><td>
Match messages that have the specified custom flag set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_HasCustomFlags">HasCustomFlags</a></td><td>
Match messages that have the specified custom flags set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_HasFlags">HasFlags</a></td><td>
Match messages that have the specified flags set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_HasGMailLabel">HasGMailLabel</a></td><td>
Match messages that have the specified GMail label.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_Header">Header</a></td><td> **Obsolete. **
Match messages where the specified header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_HeaderContains">HeaderContains</a></td><td>
Match messages where the specified header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_LargerThan">LargerThan</a></td><td>
Match messages that are larger than the specified number of octets.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_MessageContains">MessageContains</a></td><td>
Match messages where the raw message contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_Not">Not</a></td><td>
Create a logical negation of the specified expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_OlderThan">OlderThan</a></td><td>
Match messages older than the specified number of seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Search_SearchQuery_Or">Or(SearchQuery)</a></td><td>
Create a conditional OR operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_Or_1">Or(SearchQuery, SearchQuery)</a></td><td>
Create a conditional OR operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_SentAfter">SentAfter</a></td><td>
Match messages that were sent after the specified date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_SentBefore">SentBefore</a></td><td>
Match messages that were sent before the specified date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_SentOn">SentOn</a></td><td>
Match messages that were sent on the specified date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_SmallerThan">SmallerThan</a></td><td>
Match messages that are smaller than the specified number of octets.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_SubjectContains">SubjectContains</a></td><td>
Match messages where the Subject header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_ToContains">ToContains</a></td><td>
Match messages where the To header contains the specified text.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_Uids">Uids</a></td><td>
Limit the search query to messages with the specified unique identifiers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_Search_SearchQuery_YoungerThan">YoungerThan</a></td><td>
Match messages younger than the specified number of seconds.</td></tr></table>&nbsp;
<a href="#searchquery-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_All">All</a></td><td>
Match all messages in the folder.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_Answered">Answered</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Answered</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_Deleted">Deleted</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Deleted</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_Draft">Draft</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Draft</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_Flagged">Flagged</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Flagged</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_New">New</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Recent</a> flag set but not the <a href="T_MailKit_MessageFlags">Seen</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_NotAnswered">NotAnswered</a></td><td>
Match messages that do not have the <a href="T_MailKit_MessageFlags">Answered</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_NotDeleted">NotDeleted</a></td><td>
Match messages that do not have the <a href="T_MailKit_MessageFlags">Deleted</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_NotDraft">NotDraft</a></td><td>
Match messages that do not have the <a href="T_MailKit_MessageFlags">Draft</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_NotFlagged">NotFlagged</a></td><td>
Match messages that do not have the <a href="T_MailKit_MessageFlags">Flagged</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_NotRecent">NotRecent</a></td><td>
Match messages that do not have the <a href="T_MailKit_MessageFlags">Recent</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_NotSeen">NotSeen</a></td><td>
Match messages that do not have the <a href="T_MailKit_MessageFlags">Seen</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_Recent">Recent</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Recent</a> flag set.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_SearchQuery_Seen">Seen</a></td><td>
Match messages with the <a href="T_MailKit_MessageFlags">Seen</a> flag set.</td></tr></table>&nbsp;
<a href="#searchquery-class">Back to Top</a>

## Remarks
A specialized query for searching messages in a <a href="T_MailKit_IMailFolder">IMailFolder</a>.

## See Also


#### Reference
<a href="N_MailKit_Search">MailKit.Search Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.Search.SearchQuery<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_BinarySearchQuery">MailKit.Search.BinarySearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_DateSearchQuery">MailKit.Search.DateSearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_FilterSearchQuery">MailKit.Search.FilterSearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_HeaderSearchQuery">MailKit.Search.HeaderSearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_NumericSearchQuery">MailKit.Search.NumericSearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_TextSearchQuery">MailKit.Search.TextSearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_UidSearchQuery">MailKit.Search.UidSearchQuery</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_Search_UnarySearchQuery">MailKit.Search.UnarySearchQuery</a><br />