# MailboxAddress Class
 

A mailbox address, as specified by rfc822.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_InternetAddress">MimeKit.InternetAddress</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.MailboxAddress<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_Cryptography_SecureMailboxAddress">MimeKit.Cryptography.SecureMailboxAddress</a><br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class MailboxAddress : InternetAddress
```

The MailboxAddress type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress__ctor_1">MailboxAddress(String)</a></td><td>
Initializes a new instance of the MailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress__ctor">MailboxAddress(IEnumerable(String), String)</a></td><td>
Initializes a new instance of the MailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress__ctor_3">MailboxAddress(String, String)</a></td><td>
Initializes a new instance of the MailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress__ctor_2">MailboxAddress(String, IEnumerable(String), String)</a></td><td>
Initializes a new instance of the MailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress__ctor_5">MailboxAddress(Encoding, String, String)</a></td><td>
Initializes a new instance of the MailboxAddress class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress__ctor_4">MailboxAddress(Encoding, String, IEnumerable(String), String)</a></td><td>
Initializes a new instance of the MailboxAddress class.</td></tr></table>&nbsp;
<a href="#mailboxaddress-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MailboxAddress_Address">Address</a></td><td>
Gets or sets the mailbox address.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Encoding">Encoding</a></td><td>
Gets or sets the character encoding to use when encoding the name of the address.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MailboxAddress_IsInternational">IsInternational</a></td><td>
Gets whether or not the address is an international address.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_InternetAddress_Name">Name</a></td><td>
Gets or sets the display name of the address.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MailboxAddress_Route">Route</a></td><td>
Gets the mailbox route.</td></tr></table>&nbsp;
<a href="#mailboxaddress-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress_Clone">Clone</a></td><td>
Clone the mailbox address.
 (Overrides <a href="M_MimeKit_InternetAddress_Clone">InternetAddress.Clone()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_CompareTo">CompareTo</a></td><td>
Compares two internet addresses.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_DecodeAddrspec">DecodeAddrspec</a></td><td>
Decode an addrspec token according to IDN decoding rules.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_EncodeAddrspec">EncodeAddrspec</a></td><td>
Encode an addrspec token according to IDN encoding rules.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress_Equals">Equals(InternetAddress)</a></td><td>
Determines whether the specified MailboxAddress is equal to the current MailboxAddress.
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
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_4">Parse(Byte[])</a></td><td>
Parses the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_7">Parse(String)</a></td><td>
Parses the given text into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_5">Parse(Byte[], Int32)</a></td><td>
Parses the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse">Parse(ParserOptions, Byte[])</a></td><td>
Parses the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_3">Parse(ParserOptions, String)</a></td><td>
Parses the given text into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_6">Parse(Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_1">Parse(ParserOptions, Byte[], Int32)</a></td><td>
Parses the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_Parse_2">Parse(ParserOptions, Byte[], Int32, Int32)</a></td><td>
Parses the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString">ToString()</a></td><td>
Returns a string representation of a <a href="T_MimeKit_InternetAddress">InternetAddress</a> suitable for display.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_InternetAddress_ToString_2">ToString(Boolean)</a></td><td>
Returns a string representation of the <a href="T_MimeKit_InternetAddress">InternetAddress</a>, optionally encoding it for transport.
 (Inherited from <a href="T_MimeKit_InternetAddress">InternetAddress</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MailboxAddress_ToString">ToString(FormatOptions, Boolean)</a></td><td>
Returns a string representation of the MailboxAddress, optionally encoding it for transport.
 (Overrides <a href="M_MimeKit_InternetAddress_ToString_1">InternetAddress.ToString(FormatOptions, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_4">TryParse(Byte[], MailboxAddress)</a></td><td>
Tries to parse the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_7">TryParse(String, MailboxAddress)</a></td><td>
Tries to parse the given text into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_5">TryParse(Byte[], Int32, MailboxAddress)</a></td><td>
Tries to parse the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse">TryParse(ParserOptions, Byte[], MailboxAddress)</a></td><td>
Tries to parse the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_3">TryParse(ParserOptions, String, MailboxAddress)</a></td><td>
Tries to parse the given text into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_6">TryParse(Byte[], Int32, Int32, MailboxAddress)</a></td><td>
Tries to parse the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_1">TryParse(ParserOptions, Byte[], Int32, MailboxAddress)</a></td><td>
Tries to parse the given input buffer into a new MailboxAddress instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, MailboxAddress)</a></td><td>
Tries to parse the given input buffer into a new MailboxAddress instance.</td></tr></table>&nbsp;
<a href="#mailboxaddress-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_op_Explicit_1">Explicit(MailAddress to MailboxAddress)</a></td><td>
Explicit cast to convert a <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a> to a MailboxAddress.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MailboxAddress_op_Explicit">Explicit(MailboxAddress to MailAddress)</a></td><td>
Explicit cast to convert a MailboxAddress to a <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">MailAddress</a>.</td></tr></table>&nbsp;
<a href="#mailboxaddress-class">Back to Top</a>

## Remarks
Represents a mailbox address (commonly referred to as an email address) for a single recipient.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />