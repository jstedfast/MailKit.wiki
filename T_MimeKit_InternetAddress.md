# InternetAddress Class
 

An internet address, as specified by rfc0822.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.InternetAddress<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_GroupAddress">MimeKit.GroupAddress</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_MailboxAddress">MimeKit.MailboxAddress</a><br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public abstract class InternetAddress : IComparable<InternetAddress>, 
	IEquatable<InternetAddress>
```

The InternetAddress type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_InternetAddress__ctor">InternetAddress</a></td><td>
Initializes a new instance of the InternetAddress class.</td></tr></table>&nbsp;
<a href="#internetaddress-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Encoding">Encoding</a></td><td>
Gets or sets the character encoding to use when encoding the name of the address.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Name">Name</a></td><td>
Gets or sets the display name of the address.</td></tr></table>&nbsp;
<a href="#internetaddress-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_Clone">Clone</a></td><td>
Clone the address.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_CompareTo">CompareTo</a></td><td>
Compares two internet addresses.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_Equals">Equals(InternetAddress)</a></td><td>
Determines whether the specified InternetAddress is equal to the current InternetAddress.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_InternetAddress_OnChanged">OnChanged</a></td><td>
Raises the internal changed event used by <a href="T_MimeKit_MimeMessage">MimeMessage</a> to keep headers in sync.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_4">Parse(Byte[])</a></td><td>
Parses the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_7">Parse(String)</a></td><td>
Parses the given text into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_5">Parse(Byte[], Int32)</a></td><td>
Parses the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse">Parse(ParserOptions, Byte[])</a></td><td>
Parses the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_3">Parse(ParserOptions, String)</a></td><td>
Parses the given text into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_6">Parse(Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_1">Parse(ParserOptions, Byte[], Int32)</a></td><td>
Parses the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_Parse_2">Parse(ParserOptions, Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString">ToString()</a></td><td>
Returns a string representation of a InternetAddress suitable for display.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString_2">ToString(Boolean)</a></td><td>
Returns a string representation of the InternetAddress, optionally encoding it for transport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString_1">ToString(FormatOptions, Boolean)</a></td><td>
Returns a string representation of the InternetAddress, optionally encoding it for transport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_4">TryParse(Byte[], InternetAddress)</a></td><td>
Tries to parse the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_7">TryParse(String, InternetAddress)</a></td><td>
Tries to parse the given text into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_5">TryParse(Byte[], Int32, InternetAddress)</a></td><td>
Tries to parse the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse">TryParse(ParserOptions, Byte[], InternetAddress)</a></td><td>
Tries to parse the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_3">TryParse(ParserOptions, String, InternetAddress)</a></td><td>
Tries to parse the given text into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_6">TryParse(Byte[], Int32, Int32, InternetAddress)</a></td><td>
Tries to parse the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_1">TryParse(ParserOptions, Byte[], Int32, InternetAddress)</a></td><td>
Tries to parse the given input buffer into a new InternetAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_InternetAddress_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, InternetAddress)</a></td><td>
Tries to parse the given input buffer into a new InternetAddress instance.</td></tr></table>&nbsp;
<a href="#internetaddress-class">Back to Top</a>

## Remarks

A InternetAddress can be any type of address defined by the original Internet Message specification.

There are effectively two (2) types of addresses: mailboxes and groups.

Mailbox addresses are what are most commonly known as email addresses and are represented by the <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> class.

Group addresses are themselves lists of addresses and are represented by the <a href="T_MimeKit_GroupAddress">GroupAddress</a> class. While rare, it is still important to handle these types of addresses. They typically only contain mailbox addresses, but may also contain other group addresses.


## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />