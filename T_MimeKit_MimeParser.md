# MimeParser Class
 

A MIME message and entity parser.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.MimeParser<br />
**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class MimeParser : IEnumerable<MimeMessage>, 
	IEnumerable
```

The MimeParser type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser__ctor_3">MimeParser(Stream, Boolean)</a></td><td>
Initializes a new instance of the MimeParser class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser__ctor_2">MimeParser(Stream, MimeFormat, Boolean)</a></td><td>
Initializes a new instance of the MimeParser class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser__ctor_1">MimeParser(ParserOptions, Stream, Boolean)</a></td><td>
Initializes a new instance of the MimeParser class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser__ctor">MimeParser(ParserOptions, Stream, MimeFormat, Boolean)</a></td><td>
Initializes a new instance of the MimeParser class.</td></tr></table>&nbsp;
<a href="#mimeparser-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeParser_IsEndOfStream">IsEndOfStream</a></td><td>
Gets a value indicating whether the parser has reached the end of the input stream.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeParser_MboxMarker">MboxMarker</a></td><td>
Gets the most recent mbox marker.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeParser_MboxMarkerOffset">MboxMarkerOffset</a></td><td>
Gets the most recent mbox marker offset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_MimeParser_Position">Position</a></td><td>
Gets the current position of the parser within the stream.</td></tr></table>&nbsp;
<a href="#mimeparser-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_GetEnumerator">GetEnumerator</a></td><td>
Enumerates the messages in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_ParseEntity">ParseEntity</a></td><td>
Parses an entity from the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_ParseHeaders">ParseHeaders</a></td><td>
Parses a list of headers from the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_ParseMessage">ParseMessage</a></td><td>
Parses a message from the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_SetStream_3">SetStream(Stream, Boolean)</a></td><td>
Sets the stream to parse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_SetStream_2">SetStream(Stream, MimeFormat, Boolean)</a></td><td>
Sets the stream to parse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_SetStream_1">SetStream(ParserOptions, Stream, Boolean)</a></td><td>
Sets the stream to parse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_MimeParser_SetStream">SetStream(ParserOptions, Stream, MimeFormat, Boolean)</a></td><td>
Sets the stream to parse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mimeparser-class">Back to Top</a>

## Remarks
A MIME parser is used to parse <a href="T_MimeKit_MimeMessage">MimeMessage</a> and <a href="T_MimeKit_MimeEntity">MimeEntity</a> objects from arbitrary streams.

## See Also


#### Reference
<a href="N_MimeKit">MimeKit Namespace</a><br />