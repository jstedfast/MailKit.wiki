# OrderBy Class
 

Specifies a sort order for search results.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.Search.OrderBy<br />
**Namespace:**&nbsp;<a href="N_MailKit_Search">MailKit.Search</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class OrderBy
```

The OrderBy type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Search_OrderBy__ctor">OrderBy</a></td><td>
Initializes a new instance of the OrderBy class.</td></tr></table>&nbsp;
<a href="#orderby-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Search_OrderBy_Order">Order</a></td><td>
Gets the sort order.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Search_OrderBy_Type">Type</a></td><td>
Gets the field used for sorting.</td></tr></table>&nbsp;
<a href="#orderby-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#orderby-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_Arrival">Arrival</a></td><td>
Sort results by arrival date in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_Cc">Cc</a></td><td>
Sort results by the first email address in the Cc header in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_Date">Date</a></td><td>
Sort results by the sent date in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_DisplayFrom">DisplayFrom</a></td><td>
Sort results by the first display name in the From header in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_DisplayTo">DisplayTo</a></td><td>
Sort results by the first display name in the To header in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_From">From</a></td><td>
Sort results by the first email address in the From header in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseArrival">ReverseArrival</a></td><td>
Sort results by arrival date in desending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseCc">ReverseCc</a></td><td>
Sort results by the first email address in the Cc header in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseDate">ReverseDate</a></td><td>
Sort results by the sent date in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseDisplayFrom">ReverseDisplayFrom</a></td><td>
Sort results by the first display name in the From header in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseDisplayTo">ReverseDisplayTo</a></td><td>
Sort results by the first display name in the To header in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseFrom">ReverseFrom</a></td><td>
Sort results by the first email address in the From header in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseSize">ReverseSize</a></td><td>
Sort results by the message size in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseSubject">ReverseSubject</a></td><td>
Sort results by the Subject header in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_ReverseTo">ReverseTo</a></td><td>
Sort results by the first email address in the To header in descending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_Size">Size</a></td><td>
Sort results by the message size in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_Subject">Subject</a></td><td>
Sort results by the Subject header in ascending order.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_Search_OrderBy_To">To</a></td><td>
Sort results by the first email address in the To header in ascending order.</td></tr></table>&nbsp;
<a href="#orderby-class">Back to Top</a>

## Remarks
You can combine multiple OrderBy rules to specify the sort order that <a href="M_MailKit_IMailFolder_Search_4">Search(SearchQuery, IList(OrderBy), CancellationToken)</a> should return the results in.

## See Also


#### Reference
<a href="N_MailKit_Search">MailKit.Search Namespace</a><br />