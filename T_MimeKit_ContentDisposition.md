# ContentDisposition Class
 

A class representing a Content-Disposition header value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.ContentDisposition<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class ContentDisposition
```

The ContentDisposition type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentDisposition__ctor">ContentDisposition()</a></td><td>
Initializes a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentDisposition__ctor_1">ContentDisposition(String)</a></td><td>
Initializes a new instance of the ContentDisposition class.</td></tr></table>&nbsp;
<a href="#contentdisposition-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_CreationDate">CreationDate</a></td><td>
Gets or sets the creation-date parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_Disposition">Disposition</a></td><td>
Gets or sets the disposition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_ContentDisposition_FileName">FileName</a></td><td>
Gets or sets the name of the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_IsAttachment">IsAttachment</a></td><td>
Gets or sets a value indicating whether the <a href="T_MimeKit_MimePart">MimePart</a> is an attachment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_ModificationDate">ModificationDate</a></td><td>
Gets or sets the modification-date parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_Parameters">Parameters</a></td><td>
Gets the parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_ReadDate">ReadDate</a></td><td>
Gets or sets the read-date parameter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_ContentDisposition_Size">Size</a></td><td>
Gets or sets the size parameter.</td></tr></table>&nbsp;
<a href="#contentdisposition-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_4">Parse(Byte[])</a></td><td>
Parse the specified input buffer into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_7">Parse(String)</a></td><td>
Parse the specified text into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_5">Parse(Byte[], Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse">Parse(ParserOptions, Byte[])</a></td><td>
Parse the specified input buffer into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_3">Parse(ParserOptions, String)</a></td><td>
Parse the specified text into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_6">Parse(Byte[], Int32, Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_1">Parse(ParserOptions, Byte[], Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_Parse_2">Parse(ParserOptions, Byte[], Int32, Int32)</a></td><td>
Parse the specified input buffer into a new instance of the ContentDisposition class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentDisposition_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current ContentDisposition.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentDisposition_ToString_2">ToString(Encoding, Boolean)</a></td><td>
Serializes the ContentDisposition to a string, optionally encoding the parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_ContentDisposition_ToString_1">ToString(FormatOptions, Encoding, Boolean)</a></td><td>
Serializes the ContentDisposition to a string, optionally encoding the parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_4">TryParse(Byte[], ContentDisposition)</a></td><td>
Tries to parse the given input buffer into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_7">TryParse(String, ContentDisposition)</a></td><td>
Tries to parse the given text into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_5">TryParse(Byte[], Int32, ContentDisposition)</a></td><td>
Tries to parse the given input buffer into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse">TryParse(ParserOptions, Byte[], ContentDisposition)</a></td><td>
Tries to parse the given input buffer into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_3">TryParse(ParserOptions, String, ContentDisposition)</a></td><td>
Tries to parse the given text into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_6">TryParse(Byte[], Int32, Int32, ContentDisposition)</a></td><td>
Tries to parse the given input buffer into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_1">TryParse(ParserOptions, Byte[], Int32, ContentDisposition)</a></td><td>
Tries to parse the given input buffer into a new ContentDisposition instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_ContentDisposition_TryParse_2">TryParse(ParserOptions, Byte[], Int32, Int32, ContentDisposition)</a></td><td>
Tries to parse the given input buffer into a new ContentDisposition instance.</td></tr></table>&nbsp;
<a href="#contentdisposition-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MimeKit_ContentDisposition_Attachment">Attachment</a></td><td>
The attachment disposition.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MimeKit_ContentDisposition_FormData">FormData</a></td><td>
The form-data disposition.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MimeKit_ContentDisposition_Inline">Inline</a></td><td>
The inline disposition.</td></tr></table>&nbsp;
<a href="#contentdisposition-class">Back to Top</a>

## Remarks
The Content-Disposition header is a way for the originating client to suggest to the receiving client whether to present the part to the user as an attachment or as part of the content (inline).

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />