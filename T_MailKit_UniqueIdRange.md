# UniqueIdRange Class
 

A range of <a href="T_MailKit_UniqueId">UniqueId</a> items.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.UniqueIdRange<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class UniqueIdRange : IList<UniqueId>, 
	ICollection<UniqueId>, IEnumerable<UniqueId>, IEnumerable
```

The UniqueIdRange type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange__ctor">UniqueIdRange(UniqueId, UniqueId)</a></td><td>
Initializes a new instance of the UniqueIdRange class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange__ctor_1">UniqueIdRange(UInt32, UInt32, UInt32)</a></td><td>
Initializes a new instance of the UniqueIdRange class.</td></tr></table>&nbsp;
<a href="#uniqueidrange-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_Count">Count</a></td><td>
Get the number of unique identifiers in the range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_End">End</a></td><td>
Get the end of the unique identifier range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_IsReadOnly">IsReadOnly</a></td><td>
Get whether or not the range is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_Item">Item</a></td><td>
Gets or sets the unique identifier at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_Max">Max</a></td><td>
Gets the maximum unique identifier in the range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_Min">Min</a></td><td>
Gets the minimum unique identifier in the range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_Start">Start</a></td><td>
Get the start of the unique identifier range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdRange_Validity">Validity</a></td><td>
Gets the validity, if non-zero.</td></tr></table>&nbsp;
<a href="#uniqueidrange-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_Add">Add</a></td><td>
Adds the unique identifier to the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_Clear">Clear</a></td><td>
Clears the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_Contains">Contains</a></td><td>
Checks if the range contains the specified unique id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_CopyTo">CopyTo</a></td><td>
Copies all of the unique ids in the range to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the range of unique ids.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_IndexOf">IndexOf</a></td><td>
Gets the index of the specified unique id, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_Insert">Insert</a></td><td>
Inserts the specified unique identifier at the given index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_Remove">Remove</a></td><td>
Removes the unique identifier from the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_RemoveAt">RemoveAt</a></td><td>
Removes the unique identifier at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdRange_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current UniqueIdRange.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueIdRange_TryParse">TryParse(String, UniqueIdRange)</a></td><td>
Attempt to parse a unique identifier range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueIdRange_TryParse_1">TryParse(String, UInt32, UniqueIdRange)</a></td><td>
Attempt to parse a unique identifier range.</td></tr></table>&nbsp;
<a href="#uniqueidrange-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MailKit_UniqueIdRange_All">All</a></td><td>
A UniqueIdRange that encompases all messages in the folder.</td></tr></table>&nbsp;
<a href="#uniqueidrange-class">Back to Top</a>

## Remarks
When dealing with a large range, it is more efficient to use a UniqueIdRange than a typical IList<<a href="T_MailKit_UniqueId">UniqueId</a>>.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />