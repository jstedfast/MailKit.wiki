# Header Class
 

A class representing a Message or MIME header.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Header<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class Header
```

The Header type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header__ctor_2">Header(String, String)</a></td><td>
Initializes a new instance of the Header class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header__ctor">Header(HeaderId, String)</a></td><td>
Initializes a new instance of the Header class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header__ctor_1">Header(String, HeaderId, String)</a></td><td>
Initializes a new instance of the Header class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header__ctor_3">Header(String, String, String)</a></td><td>
Initializes a new instance of the Header class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header__ctor_4">Header(Encoding, HeaderId, String)</a></td><td>
Initializes a new instance of the Header class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header__ctor_5">Header(Encoding, String, String)</a></td><td>
Initializes a new instance of the Header class.</td></tr></table>&nbsp;
<a href="#header-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Header_Field">Field</a></td><td>
Gets the name of the header field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Header_Id">Id</a></td><td>
Gets the header identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Header_Offset">Offset</a></td><td>
Gets the stream offset of the beginning of the header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Header_RawField">RawField</a></td><td>
Gets the raw field name of the header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Header_RawValue">RawValue</a></td><td>
Gets the raw value of the header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Header_Value">Value</a></td><td>
Gets or sets the header value.</td></tr></table>&nbsp;
<a href="#header-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_Clone">Clone</a></td><td>
Clone the header.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_GetValue">GetValue(String)</a></td><td>
Gets the header value using the specified charset.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_GetValue_1">GetValue(Encoding)</a></td><td>
Gets the header value using the specified character encoding.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_SetValue_2">SetValue(String, String)</a></td><td>
Sets the header value using the specified charset.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_SetValue_3">SetValue(Encoding, String)</a></td><td>
Sets the header value using the specified character encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_SetValue">SetValue(FormatOptions, String, String)</a></td><td>
Sets the header value using the specified formatting options and charset.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_SetValue_1">SetValue(FormatOptions, Encoding, String)</a></td><td>
Sets the header value using the specified formatting options and character encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Header_ToString">ToString</a></td><td>
Returns a string representation of the header.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_4">TryParse(Byte[], Header)</a></td><td>
Tries to parse the given input buffer into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_7">TryParse(String, Header)</a></td><td>
Tries to parse the given text into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_5">TryParse(Byte[], Int32, Header)</a></td><td>
Tries to parse the given input buffer into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse">TryParse(ParserOptions, Byte[], Header)</a></td><td>
Tries to parse the given input buffer into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_3">TryParse(ParserOptions, String, Header)</a></td><td>
Tries to parse the given text into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_6">TryParse(Byte[], Int32, Int32, Header)</a></td><td>
Tries to parse the given input buffer into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_1">TryParse(ParserOptions, Byte[], Int32, Header)</a></td><td>
Tries to parse the given input buffer into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, Header)</a></td><td>
Tries to parse the given input buffer into a new Header instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_Header_Unfold">Unfold</a></td><td>
Unfold the specified header value.</td></tr></table>&nbsp;
<a href="#header-class">Back to Top</a>

## Remarks
Represents a single header field and value pair.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />