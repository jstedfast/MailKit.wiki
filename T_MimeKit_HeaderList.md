# HeaderList Class
 

A list of <a href="T_MimeKit_Header">Header</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.HeaderList<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public sealed class HeaderList : IList<Header>, 
	ICollection<Header>, IEnumerable<Header>, IEnumerable
```

The HeaderList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList__ctor">HeaderList</a></td><td>
Initializes a new instance of the HeaderList class.</td></tr></table>&nbsp;
<a href="#headerlist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_HeaderList_Count">Count</a></td><td>
Gets the number of headers in the list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_HeaderList_IsReadOnly">IsReadOnly</a></td><td>
Gets whether or not the header list is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_HeaderList_Item_1">Item(Int32)</a></td><td>
Gets or sets the <a href="T_MimeKit_Header">Header</a> at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_HeaderList_Item_2">Item(String)</a></td><td>
Gets or sets the value of the first occurance of a header with the specified field name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_HeaderList_Item">Item(HeaderId)</a></td><td>
Gets or sets the value of the first occurance of a header with the specified field name.</td></tr></table>&nbsp;
<a href="#headerlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Add">Add(Header)</a></td><td>
Adds the specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Add_3">Add(String, String)</a></td><td>
Adds a header with the specified field and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Add_1">Add(HeaderId, String)</a></td><td>
Adds a header with the specified field and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Add_4">Add(String, Encoding, String)</a></td><td>
Adds a header with the specified field and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Add_2">Add(HeaderId, Encoding, String)</a></td><td>
Adds a header with the specified field and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Clear">Clear</a></td><td>
Clears the header list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Contains_2">Contains(String)</a></td><td>
Checks if the HeaderList contains a header with the specified field name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Contains">Contains(Header)</a></td><td>
Checks if the HeaderList contains the specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Contains_1">Contains(HeaderId)</a></td><td>
Checks if the HeaderList contains a header with the specified field name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_CopyTo">CopyTo</a></td><td>
Copies all of the headers in the HeaderList to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the list of headers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_IndexOf_2">IndexOf(String)</a></td><td>
Gets the index of the requested header, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_IndexOf">IndexOf(Header)</a></td><td>
Gets the index of the requested header, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_IndexOf_1">IndexOf(HeaderId)</a></td><td>
Gets the index of the requested header, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Insert">Insert(Int32, Header)</a></td><td>
Inserts the specified header at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Insert_1">Insert(Int32, HeaderId, String)</a></td><td>
Inserts a header with the specified field and value at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Insert_3">Insert(Int32, String, String)</a></td><td>
Inserts a header with the specified field and value at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Insert_2">Insert(Int32, HeaderId, Encoding, String)</a></td><td>
Inserts a header with the specified field and value at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Insert_4">Insert(Int32, String, Encoding, String)</a></td><td>
Inserts a header with the specified field and value at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_LastIndexOf_1">LastIndexOf(String)</a></td><td>
Gets the last index of the requested header, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_LastIndexOf">LastIndexOf(HeaderId)</a></td><td>
Gets the last index of the requested header, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_HeaderList_Load_2">Load(Stream, CancellationToken)</a></td><td>
Load a HeaderList from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_HeaderList_Load_3">Load(String, CancellationToken)</a></td><td>
Load a HeaderList from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_HeaderList_Load">Load(ParserOptions, Stream, CancellationToken)</a></td><td>
Load a HeaderList from the specified stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_HeaderList_Load_1">Load(ParserOptions, String, CancellationToken)</a></td><td>
Load a HeaderList from the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Remove_2">Remove(String)</a></td><td>
Removes the first occurance of the specified header field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Remove">Remove(Header)</a></td><td>
Removes the specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Remove_1">Remove(HeaderId)</a></td><td>
Removes the first occurance of the specified header field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_RemoveAll_1">RemoveAll(String)</a></td><td>
Removes all of the headers matching the specified field name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_RemoveAll">RemoveAll(HeaderId)</a></td><td>
Removes all of the headers matching the specified field name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_RemoveAt">RemoveAt</a></td><td>
Removes the header at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Replace">Replace(Header)</a></td><td>
Replaces all headers with identical field names with the single specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Replace_3">Replace(String, String)</a></td><td>
Replaces all headers with identical field names with the single specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Replace_1">Replace(HeaderId, String)</a></td><td>
Replaces all headers with identical field names with the single specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Replace_4">Replace(String, Encoding, String)</a></td><td>
Replaces all headers with identical field names with the single specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_Replace_2">Replace(HeaderId, Encoding, String)</a></td><td>
Replaces all headers with identical field names with the single specified header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_WriteTo_1">WriteTo(Stream, CancellationToken)</a></td><td>
Writes the HeaderList to the specified output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_HeaderList_WriteTo">WriteTo(FormatOptions, Stream, CancellationToken)</a></td><td>
Writes the HeaderList to the specified output stream.</td></tr></table>&nbsp;
<a href="#headerlist-class">Back to Top</a>

## Remarks
Represents a list of headers as found in a <a href="T_MimeKit_MimeMessage">MimeMessage</a> or <a href="T_MimeKit_MimeEntity">MimeEntity</a>.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />