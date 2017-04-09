# AttachmentCollection Class
 

A collection of attachments.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.AttachmentCollection<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class AttachmentCollection : IList<MimeEntity>, 
	ICollection<MimeEntity>, IEnumerable<MimeEntity>, IEnumerable
```

The AttachmentCollection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection__ctor">AttachmentCollection()</a></td><td>
Initializes a new instance of the AttachmentCollection class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection__ctor_1">AttachmentCollection(Boolean)</a></td><td>
Initializes a new instance of the AttachmentCollection class.</td></tr></table>&nbsp;
<a href="#attachmentcollection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_AttachmentCollection_Count">Count</a></td><td>
Gets the number of attachments currently in the collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_AttachmentCollection_IsReadOnly">IsReadOnly</a></td><td>
Gets whther or not the collection is read-only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_AttachmentCollection_Item">Item</a></td><td>
Gets or sets the <a href="T_MimeKit_MimeEntity">MimeEntity</a> at the specified index.</td></tr></table>&nbsp;
<a href="#attachmentcollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add_1">Add(String)</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add">Add(MimeEntity)</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add_2">Add(String, ContentType)</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add_3">Add(String, Byte[])</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add_5">Add(String, Stream)</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add_4">Add(String, Byte[], ContentType)</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Add_6">Add(String, Stream, ContentType)</a></td><td>
Add the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Clear">Clear</a></td><td>
Clears the attachment collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Contains">Contains</a></td><td>
Checks if the collection contains the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_CopyTo">CopyTo</a></td><td>
Copies all of the attachments in the collection to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the list of attachments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_IndexOf">IndexOf</a></td><td>
Gets the index of the requested attachment, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Insert">Insert</a></td><td>
Inserts the specified attachment at the given index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_Remove">Remove</a></td><td>
Removes the specified attachment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_AttachmentCollection_RemoveAt">RemoveAt</a></td><td>
Removes the attachment at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#attachmentcollection-class">Back to Top</a>

## Remarks
The AttachmentCollection is only used when building a message body with a <a href="T_MimeKit_BodyBuilder">BodyBuilder</a>.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />