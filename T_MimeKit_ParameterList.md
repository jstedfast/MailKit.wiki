# ParameterList Class
 

A list of parameters, as found in the Content-Type and Content-Disposition headers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.ParameterList<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class ParameterList : IList<Parameter>, 
	ICollection<Parameter>, IEnumerable<Parameter>, IEnumerable
```

The ParameterList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList__ctor">ParameterList</a></td><td>
Initializes a new instance of the ParameterList class.</td></tr></table>&nbsp;
<a href="#parameterlist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParameterList_Count">Count</a></td><td>
Gets the number of parameters in the ParameterList.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParameterList_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether this instance is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParameterList_Item">Item(Int32)</a></td><td>
Gets or sets the <a href="T_MimeKit_Parameter">Parameter</a> at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ParameterList_Item_1">Item(String)</a></td><td>
Gets or sets the value of a parameter with the specified name.</td></tr></table>&nbsp;
<a href="#parameterlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Add">Add(Parameter)</a></td><td>
Adds the specified parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Add_1">Add(String, String)</a></td><td>
Adds a parameter with the specified name and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Add_2">Add(String, String, String)</a></td><td>
Adds a parameter with the specified name and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Add_3">Add(Encoding, String, String)</a></td><td>
Adds a parameter with the specified name and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Clear">Clear</a></td><td>
Clears the parameter list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Contains_1">Contains(String)</a></td><td>
Checks if the ParameterList contains a parameter with the specified name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Contains">Contains(Parameter)</a></td><td>
Checks if the ParameterList contains the specified parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_CopyTo">CopyTo</a></td><td>
Copies all of the contained parameters to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the list of parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_IndexOf_1">IndexOf(String)</a></td><td>
Gets the index of the requested parameter, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_IndexOf">IndexOf(Parameter)</a></td><td>
Gets the index of the requested parameter, if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Insert">Insert(Int32, Parameter)</a></td><td>
Inserts the specified parameter at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Insert_1">Insert(Int32, String, String)</a></td><td>
Inserts a parameter with the specified name and value at the given index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Remove_1">Remove(String)</a></td><td>
Removes the specified parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_Remove">Remove(Parameter)</a></td><td>
Removes the specified parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_RemoveAt">RemoveAt</a></td><td>
Removes the parameter at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_ToString">ToString</a></td><td>
Returns a string representation of the parameters in the ParameterList.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_TryGetValue">TryGetValue(String, Parameter)</a></td><td>
Gets the parameter with the specified name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ParameterList_TryGetValue_1">TryGetValue(String, String)</a></td><td>
Gets the value of the parameter with the specified name.</td></tr></table>&nbsp;
<a href="#parameterlist-class">Back to Top</a>

## Remarks
Parameters are used by both <a href="T_MimeKit_ContentType">ContentType</a> and <a href="T_MimeKit_ContentDisposition">ContentDisposition</a>.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />