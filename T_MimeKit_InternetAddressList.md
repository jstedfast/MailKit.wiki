# InternetAddressList Class
 

A list of email addresses.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.InternetAddressList<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class InternetAddressList : IList<InternetAddress>, 
	ICollection<InternetAddress>, IEnumerable<InternetAddress>, IEnumerable, 
	IEquatable<InternetAddressList>, IComparable<InternetAddressList>
```

The InternetAddressList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList__ctor">InternetAddressList()</a></td><td>
Initializes a new instance of the InternetAddressList class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList__ctor_1">InternetAddressList(IEnumerable(InternetAddress))</a></td><td>
Initializes a new instance of the InternetAddressList class.</td></tr></table>&nbsp;
<a href="#internetaddresslist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddressList_Count">Count</a></td><td>
Gets the number of addresses in the InternetAddressList.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddressList_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether this instance is read only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddressList_Item">Item</a></td><td>
Gets or sets the <a href="T_MimeKit_InternetAddress">InternetAddress</a> at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddressList_Mailboxes">Mailboxes</a></td><td>
Recursively gets all of the mailboxes contained within the InternetAddressList.</td></tr></table>&nbsp;
<a href="#internetaddresslist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_Add">Add</a></td><td>
Adds the specified address.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_AddRange">AddRange</a></td><td>
Adds a collection of addresses.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_Clear">Clear</a></td><td>
Clears the address list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_CompareTo">CompareTo</a></td><td>
Compares two internet address lists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_Contains">Contains</a></td><td>
Checks if the InternetAddressList contains the specified address.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_CopyTo">CopyTo</a></td><td>
Copies all of the addresses in the InternetAddressList to the specified array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_Equals">Equals(InternetAddressList)</a></td><td>
Determines whether the specified InternetAddressList is equal to the current InternetAddressList.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the list of addresses.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_IndexOf">IndexOf</a></td><td>
Gets the index of the specified address.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_Insert">Insert</a></td><td>
Inserts the address at the specified index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_4">Parse(Byte[])</a></td><td>
Parses the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_7">Parse(String)</a></td><td>
Parses the given text into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_5">Parse(Byte[], Int32)</a></td><td>
Parses the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse">Parse(ParserOptions, Byte[])</a></td><td>
Parses the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_3">Parse(ParserOptions, String)</a></td><td>
Parses the given text into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_6">Parse(Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_1">Parse(ParserOptions, Byte[], Int32)</a></td><td>
Parses the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_Parse_2">Parse(ParserOptions, Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_Remove">Remove</a></td><td>
Removes the specified address.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_RemoveAt">RemoveAt</a></td><td>
Removes the address at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_ToString">ToString()</a></td><td>
Returns a string representation of the email addresses in the InternetAddressList.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_ToString_2">ToString(Boolean)</a></td><td>
Returns a string representation of the email addresses in the InternetAddressList, optionally encoding them for transport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddressList_ToString_1">ToString(FormatOptions, Boolean)</a></td><td>
Returns a string representation of the email addresses in the InternetAddressList, optionally encoding them for transport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_4">TryParse(Byte[], InternetAddressList)</a></td><td>
Tries to parse the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_7">TryParse(String, InternetAddressList)</a></td><td>
Tries to parse the given text into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_5">TryParse(Byte[], Int32, InternetAddressList)</a></td><td>
Tries to parse the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse">TryParse(ParserOptions, Byte[], InternetAddressList)</a></td><td>
Tries to parse the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_3">TryParse(ParserOptions, String, InternetAddressList)</a></td><td>
Tries to parse the given text into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_6">TryParse(Byte[], Int32, Int32, InternetAddressList)</a></td><td>
Tries to parse the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_1">TryParse(ParserOptions, Byte[], Int32, InternetAddressList)</a></td><td>
Tries to parse the given input buffer into a new InternetAddressList instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, InternetAddressList)</a></td><td>
Tries to parse the given input buffer into a new InternetAddressList instance.</td></tr></table>&nbsp;
<a href="#internetaddresslist-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_op_Explicit_1">Explicit(MailAddressCollection to InternetAddressList)</a></td><td>
Explicit cast to convert a <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a> to a InternetAddressList.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddressList_op_Explicit">Explicit(InternetAddressList to MailAddressCollection)</a></td><td>
Explicit cast to convert a InternetAddressList to a <a href="http://msdn2.microsoft.com/en-us/library/ms144690" target="_blank">MailAddressCollection</a>.</td></tr></table>&nbsp;
<a href="#internetaddresslist-class">Back to Top</a>

## Remarks

An InternetAddressList may contain any number of addresses of any type defined by the original Internet Message specification.

There are effectively two (2) types of addresses: mailboxes and groups.

Mailbox addresses are what are most commonly known as email addresses and are represented by the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> class.

Group addresses are themselves lists of addresses and are represented by the <a href="T_MimeKit_GroupAddress">GroupAddress</a> class. While rare, it is still important to handle these types of addresses. They typically only contain mailbox addresses, but may also contain other group addresses.


## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />