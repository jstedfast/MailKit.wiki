# ContentType Class
 

A class representing a Content-Type header value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.ContentType<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class ContentType
```

The ContentType type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentType__ctor">ContentType</a></td><td>
Initializes a new instance of the ContentType class.</td></tr></table>&nbsp;
<a href="#contenttype-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_Boundary">Boundary</a></td><td>
Gets or sets the boundary parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_Charset">Charset</a></td><td>
Gets or sets the charset parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_Format">Format</a></td><td>
Gets or sets the format parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_MediaSubtype">MediaSubtype</a></td><td>
Gets or sets the media subtype.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_MediaType">MediaType</a></td><td>
Gets or sets the type of the media.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_MimeType">MimeType</a></td><td>
Gets the simple mime-type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_Name">Name</a></td><td>
Gets or sets the name parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentType_Parameters">Parameters</a></td><td>
Gets the parameters.</td></tr></table>&nbsp;
<a href="#contenttype-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentType_IsMimeType">IsMimeType</a></td><td>
Checks if the this instance of ContentType matches the specified MIME media type and subtype.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentType_Matches">Matches</a></td><td> **Obsolete. **
Checks if the this instance of ContentType matches the specified media type and subtype.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_4">Parse(Byte[])</a></td><td>
Parse the specified input buffer into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_7">Parse(String)</a></td><td>
Parse the specified text into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_5">Parse(Byte[], Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse">Parse(ParserOptions, Byte[])</a></td><td>
Parse the specified input buffer into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_3">Parse(ParserOptions, String)</a></td><td>
Parse the specified text into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_6">Parse(Byte[], Int32, Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_1">Parse(ParserOptions, Byte[], Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_Parse_2">Parse(ParserOptions, Byte[], Int32, Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentType class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentType_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current ContentType.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentType_ToString_2">ToString(Encoding, Boolean)</a></td><td>
Serializes the ContentType to a string, optionally encoding the parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentType_ToString_1">ToString(FormatOptions, Encoding, Boolean)</a></td><td>
Serializes the ContentType to a string, optionally encoding the parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_4">TryParse(Byte[], ContentType)</a></td><td>
Tries to parse the given input buffer into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_7">TryParse(String, ContentType)</a></td><td>
Tries to parse the given text into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_5">TryParse(Byte[], Int32, ContentType)</a></td><td>
Tries to parse the given input buffer into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse">TryParse(ParserOptions, Byte[], ContentType)</a></td><td>
Tries to parse the given input buffer into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_3">TryParse(ParserOptions, String, ContentType)</a></td><td>
Tries to parse the given text into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_6">TryParse(Byte[], Int32, Int32, ContentType)</a></td><td>
Tries to parse the given input buffer into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_1">TryParse(ParserOptions, Byte[], Int32, ContentType)</a></td><td>
Tries to parse the given input buffer into a new ContentType instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentType_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, ContentType)</a></td><td>
Tries to parse the given input buffer into a new ContentType instance.</td></tr></table>&nbsp;
<a href="#contenttype-class">Back to Top</a>

## Remarks
The Content-Type header is a way for the originating client to suggest to the receiving client the mime-type of the content and, depending on that mime-type, presentation options such as charset.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />