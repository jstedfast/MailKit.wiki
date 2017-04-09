# UniqueIdSet Class
 

A set of unique identifiers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.UniqueIdSet<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class UniqueIdSet : IList<UniqueId>, 
	ICollection<UniqueId>, IEnumerable<UniqueId>, IEnumerable
```

The UniqueIdSet type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet__ctor_1">UniqueIdSet(Boolean)</a></td><td> **Obsolete. **
Initializes a new instance of the UniqueIdSet class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet__ctor">UniqueIdSet(SortOrder)</a></td><td>
Initializes a new instance of the UniqueIdSet class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet__ctor_4">UniqueIdSet(UInt32, SortOrder)</a></td><td>
Initializes a new instance of the UniqueIdSet class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet__ctor_2">UniqueIdSet(IEnumerable(UniqueId), SortOrder)</a></td><td>
Initializes a new instance of the UniqueIdSet class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet__ctor_3">UniqueIdSet(IEnumerable(UniqueId), Boolean)</a></td><td> **Obsolete. **
Initializes a new instance of the UniqueIdSet class.</td></tr></table>&nbsp;
<a href="#uniqueidset-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdSet_Count">Count</a></td><td>
Get the number of unique ids in the set.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdSet_IsReadOnly">IsReadOnly</a></td><td>
Get whether or not the set is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdSet_Item">Item</a></td><td>
Gets or sets the unique identifier at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdSet_SortOrder">SortOrder</a></td><td>
Gets the sort order of the unique identifiers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_UniqueIdSet_Validity">Validity</a></td><td>
Gets the validity, if non-zero.</td></tr></table>&nbsp;
<a href="#uniqueidset-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_Add">Add</a></td><td>
Adds the unique identifier to the set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_AddRange">AddRange</a></td><td>
Adds all of the uids to the set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_Clear">Clear</a></td><td>
Clears the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_Contains">Contains</a></td><td>
Checks if the set contains the specified unique id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_CopyTo">CopyTo</a></td><td>
Copies all of the unique ids in the set to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the set of unique ids.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_IndexOf">IndexOf</a></td><td>
Gets the index of the specified unique id, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_Insert">Insert</a></td><td>
Inserts the specified unique identifier at the given index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_Remove">Remove</a></td><td>
Removes the unique identifier from the set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_RemoveAt">RemoveAt</a></td><td>
Removes the unique identifier at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_UniqueIdSet_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current UniqueIdSet.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueIdSet_ToString_1">ToString(IList(UniqueId))</a></td><td>
Format a generic list of unique identifiers as a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueIdSet_TryParse">TryParse(String, UniqueIdSet)</a></td><td>
Attempt to parse the specified token as a set of unique identifiers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MailKit_UniqueIdSet_TryParse_1">TryParse(String, UInt32, UniqueIdSet)</a></td><td>
Attempt to parse the specified token as a set of unique identifiers.</td></tr></table>&nbsp;
<a href="#uniqueidset-class">Back to Top</a>

## Remarks
When dealing with a large number of unique identifiers, it may be more efficient to use a UniqueIdSet than a typical IList<<a href="T_MailKit_UniqueId">UniqueId</a>>.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />