# AccessRights Class
 

A set of access rights.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MailKit.AccessRights<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class AccessRights : ICollection<AccessRight>, 
	IEnumerable<AccessRight>, IEnumerable
```

The AccessRights type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights__ctor">AccessRights()</a></td><td>
Initializes a new instance of the AccessRights class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights__ctor_2">AccessRights(String)</a></td><td>
Initializes a new instance of the AccessRights class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights__ctor_1">AccessRights(IEnumerable(AccessRight))</a></td><td>
Initializes a new instance of the AccessRights class.</td></tr></table>&nbsp;
<a href="#accessrights-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_AccessRights_Count">Count</a></td><td>
Get the number of access rights in the collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_AccessRights_IsReadOnly">IsReadOnly</a></td><td>
Get whether or not this set of access rights is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_AccessRights_Item">Item</a></td><td>
Get the access right at the specified index.</td></tr></table>&nbsp;
<a href="#accessrights-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_Add_1">Add(Char)</a></td><td>
Add the specified right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_Add">Add(AccessRight)</a></td><td>
Add the specified access right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_AddRange_1">AddRange(String)</a></td><td>
Add the rights specified by the characters in the given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_AddRange">AddRange(IEnumerable(AccessRight))</a></td><td>
Add the range of specified rights.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_Clear">Clear</a></td><td>
Clears the access rights.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_Contains">Contains</a></td><td>
Checks if the set of access rights contains the specified right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_CopyTo">CopyTo</a></td><td>
Copies all of the access rights to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_GetEnumerator">GetEnumerator</a></td><td>
Get the access rights enumerator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_Remove">Remove</a></td><td>
Removes the specified access right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_AccessRights_ToString">ToString</a></td><td>
Return a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current AccessRights.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#accessrights-class">Back to Top</a>

## Remarks
The set of access rights for a particular identity.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />