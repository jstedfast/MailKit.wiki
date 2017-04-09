# YDecoder Class
 

Incrementally decodes content encoded with the yEnc encoding.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Encodings.YDecoder<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class YDecoder : IMimeDecoder
```

The YDecoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder__ctor">YDecoder()</a></td><td>
Initializes a new instance of the YDecoder class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder__ctor_1">YDecoder(Boolean)</a></td><td>
Initializes a new instance of the YDecoder class.</td></tr></table>&nbsp;
<a href="#ydecoder-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Encodings_YDecoder_Checksum">Checksum</a></td><td>
Gets the checksum.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Encodings_YDecoder_Encoding">Encoding</a></td><td>
Gets the encoding.</td></tr></table>&nbsp;
<a href="#ydecoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder_Clone">Clone</a></td><td>
Clone the YDecoder with its current state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder_Decode">Decode(Byte*, Int32, Byte*)</a></td><td>
Decodes the specified input into the output buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder_Decode_1">Decode(Byte[], Int32, Int32, Byte[])</a></td><td>
Decodes the specified input into the output buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder_EstimateOutputLength">EstimateOutputLength</a></td><td>
Estimates the length of the output.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_YDecoder_Reset">Reset</a></td><td>
Resets the decoder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#ydecoder-class">Back to Top</a>

## Remarks

The yEncoding is an encoding that is most commonly used with Usenet and is a binary encoding that includes a 32-bit cyclic redundancy check.

For more information, see <a href="http://www.yenc.org">www.yenc.org</a>.


## See Also


#### Reference
<a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />