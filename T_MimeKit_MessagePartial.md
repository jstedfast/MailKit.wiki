# MessagePartial Class
 

A MIME part containing a partial message as its content.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_MimeEntity">MimeKit.MimeEntity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MimeKit_MimePart">MimeKit.MimePart</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.MessagePartial<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class MessagePartial : MimePart
```

The MessagePartial type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MessagePartial__ctor">MessagePartial(MimeEntityConstructorArgs)</a></td><td>
Initializes a new instance of the MessagePartial class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MessagePartial__ctor_1">MessagePartial(String, Int32, Int32)</a></td><td>
Initializes a new instance of the MessagePartial class.</td></tr></table>&nbsp;
<a href="#messagepartial-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentBase">ContentBase</a></td><td>
Gets or sets the base content URI.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentDisposition">ContentDisposition</a></td><td>
Gets or sets the content disposition.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimePart_ContentDuration">ContentDuration</a></td><td>
Gets or sets the duration of the content if available.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentId">ContentId</a></td><td>
Gets or sets the content identifier.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentLocation">ContentLocation</a></td><td>
Gets or sets the content location.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimePart_ContentMd5">ContentMd5</a></td><td>
Gets or sets the md5sum of the content.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_MimePart_ContentObject">ContentObject</a></td><td>
Gets or sets the MIME content.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimePart_ContentTransferEncoding">ContentTransferEncoding</a></td><td>
Gets or sets the content transfer encoding.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_ContentType">ContentType</a></td><td>
Gets the type of the content.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_MimeKit_MimePart_FileName">FileName</a></td><td>
Gets or sets the name of the file.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_Headers">Headers</a></td><td>
Gets the list of headers.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MessagePartial_Id">Id</a></td><td>
Gets the "id" parameter of the Content-Type header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeEntity_IsAttachment">IsAttachment</a></td><td>
Gets a value indicating whether this <a href="T_MimeKit_MimePart">MimePart</a> is an attachment.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MessagePartial_Number">Number</a></td><td>
Gets the "number" parameter of the Content-Type header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MessagePartial_Total">Total</a></td><td>
Gets the "total" parameter of the Content-Type header.</td></tr></table>&nbsp;
<a href="#messagepartial-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MessagePartial_Accept">Accept</a></td><td>
Dispatches to the specific visit method for this MIME entity.
 (Overrides <a href="M_MimeKit_MimePart_Accept">MimePart.Accept(MimeVisitor)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_ComputeContentMd5">ComputeContentMd5</a></td><td>
Computes the MD5 checksum of the content.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_GetBestEncoding_1">GetBestEncoding(EncodingConstraint, CancellationToken)</a></td><td>
Calculates the most efficient content encoding given the specified constraint.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_GetBestEncoding">GetBestEncoding(EncodingConstraint, Int32, CancellationToken)</a></td><td>
Calculates the most efficient content encoding given the specified constraint.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MessagePartial_Join_1">Join(IEnumerable(MessagePartial))</a></td><td>
Joins the specified message/partial parts into the complete message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MessagePartial_Join">Join(ParserOptions, IEnumerable(MessagePartial))</a></td><td>
Joins the specified message/partial parts into the complete message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimePart_OnHeadersChanged">OnHeadersChanged</a></td><td>
Called when the headers change in some way.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_Prepare">Prepare</a></td><td>
Prepare the MIME entity for transport using the specified encoding constraints.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_RemoveHeader">RemoveHeader</a></td><td>
Removes the header.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_SetHeader">SetHeader(String, Byte[])</a></td><td>
Sets the header using the raw value.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_SetHeader_1">SetHeader(String, String)</a></td><td>
Sets the header.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MimeKit_MessagePartial_Split">Split</a></td><td>
Splits the specified message into multiple messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MimeKit_MimeEntity">MimeEntity</a>.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MimeKit_MimeEntity_TryInit">TryInit</a></td><td>
Tries to use the given object to initialize the appropriate property.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_VerifyContentMd5">VerifyContentMd5</a></td><td>
Verifies the Content-Md5 value against an independently computed md5sum.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_5">WriteTo(Stream, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_7">WriteTo(String, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_4">WriteTo(Stream, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_6">WriteTo(String, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_1">WriteTo(FormatOptions, Stream, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_3">WriteTo(FormatOptions, String, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeEntity_WriteTo_2">WriteTo(FormatOptions, String, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimeEntity">MimeEntity</a> to the specified file.
 (Inherited from <a href="T_MimeKit_MimeEntity">MimeEntity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimePart_WriteTo">WriteTo(FormatOptions, Stream, Boolean, CancellationToken)</a></td><td>
Writes the <a href="T_MimeKit_MimePart">MimePart</a> to the specified output stream.
 (Inherited from <a href="T_MimeKit_MimePart">MimePart</a>.)</td></tr></table>&nbsp;
<a href="#messagepartial-class">Back to Top</a>

## Remarks

The "message/partial" MIME-type is used to split large messages into multiple parts, typically to work around transport systems that have size limitations (for example, some SMTP servers limit have a maximum message size that they will accept).


## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />