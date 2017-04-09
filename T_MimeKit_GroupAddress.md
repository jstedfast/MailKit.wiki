# GroupAddress Class
 

An address group, as specified by rfc0822.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.GroupAddress<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class GroupAddress : InternetAddress
```

The GroupAddress type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress__ctor">GroupAddress(String)</a></td><td>
Initializes a new instance of the GroupAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress__ctor_1">GroupAddress(String, IEnumerable(InternetAddress))</a></td><td>
Initializes a new instance of the GroupAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress__ctor_2">GroupAddress(Encoding, String)</a></td><td>
Initializes a new instance of the GroupAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress__ctor_3">GroupAddress(Encoding, String, IEnumerable(InternetAddress))</a></td><td>
Initializes a new instance of the GroupAddress class.</td></tr></table>&nbsp;
<a href="#groupaddress-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Encoding">Encoding</a></td><td>
Gets or sets the character encoding to use when encoding the name of the address.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_GroupAddress_Members">Members</a></td><td>
Gets the members of the group.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Name">Name</a></td><td>
Gets or sets the display name of the address.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr></table>&nbsp;
<a href="#groupaddress-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress_Clone">Clone</a></td><td>
Clone the group address.
 (Overrides <a href="M_MimeKit_InternetAddress_Clone">InternetAddress.Clone()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_CompareTo">CompareTo</a></td><td>
Compares two internet addresses.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress_Equals">Equals(InternetAddress)</a></td><td>
Determines whether the specified GroupAddress is equal to the current GroupAddress.
 (Overrides <a href="M_MimeKit_InternetAddress_Equals">InternetAddress.Equals(InternetAddress)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_InternetAddress_OnChanged">OnChanged</a></td><td>
Raises the internal changed event used by <a href="T_MimeKit_MimeMessage">MimeMessage</a> to keep headers in sync.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_4">Parse(Byte[])</a></td><td>
Parses the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_7">Parse(String)</a></td><td>
Parses the given text into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_5">Parse(Byte[], Int32)</a></td><td>
Parses the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse">Parse(ParserOptions, Byte[])</a></td><td>
Parses the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_3">Parse(ParserOptions, String)</a></td><td>
Parses the given text into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_6">Parse(Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_1">Parse(ParserOptions, Byte[], Int32)</a></td><td>
Parses the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_Parse_2">Parse(ParserOptions, Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString">ToString()</a></td><td>
Returns a string representation of a <a href="T_MimeKit_InternetAddress">InternetAddress</a> suitable for display.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString_2">ToString(Boolean)</a></td><td>
Returns a string representation of the <a href="T_MimeKit_InternetAddress">InternetAddress</a>, optionally encoding it for transport.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_GroupAddress_ToString">ToString(FormatOptions, Boolean)</a></td><td>
Returns a string representation of the GroupAddress, optionally encoding it for transport.
 (Overrides <a href="M_MimeKit_InternetAddress_ToString_1">InternetAddress.ToString(FormatOptions, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_4">TryParse(Byte[], GroupAddress)</a></td><td>
Tries to parse the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_7">TryParse(String, GroupAddress)</a></td><td>
Tries to parse the given text into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_5">TryParse(Byte[], Int32, GroupAddress)</a></td><td>
Tries to parse the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse">TryParse(ParserOptions, Byte[], GroupAddress)</a></td><td>
Tries to parse the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_3">TryParse(ParserOptions, String, GroupAddress)</a></td><td>
Tries to parse the given text into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_6">TryParse(Byte[], Int32, Int32, GroupAddress)</a></td><td>
Tries to parse the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_1">TryParse(ParserOptions, Byte[], Int32, GroupAddress)</a></td><td>
Tries to parse the given input buffer into a new GroupAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_GroupAddress_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, GroupAddress)</a></td><td>
Tries to parse the given input buffer into a new GroupAddress instance.</td></tr></table>&nbsp;
<a href="#groupaddress-class">Back to Top</a>

## Remarks
Group addresses are rarely used anymore. Typically, if you see a group address, it will be of the form: `"undisclosed-recipients: ;"`.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />