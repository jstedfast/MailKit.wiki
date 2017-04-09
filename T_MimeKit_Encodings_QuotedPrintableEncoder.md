# QuotedPrintableEncoder Class
 

Incrementally encodes content using the quoted-printable encoding.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;MimeKit.Encodings.QuotedPrintableEncoder<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class QuotedPrintableEncoder : IMimeEncoder
```

The QuotedPrintableEncoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_QuotedPrintableEncoder__ctor">QuotedPrintableEncoder</a></td><td>
Initializes a new instance of the QuotedPrintableEncoder class.</td></tr></table>&nbsp;
<a href="#quotedprintableencoder-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Encodings_QuotedPrintableEncoder_Encoding">Encoding</a></td><td>
Gets the encoding.</td></tr></table>&nbsp;
<a href="#quotedprintableencoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_QuotedPrintableEncoder_Clone">Clone</a></td><td>
Clone the QuotedPrintableEncoder with its current state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_QuotedPrintableEncoder_Encode">Encode</a></td><td>
Encodes the specified input into the output buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_QuotedPrintableEncoder_EstimateOutputLength">EstimateOutputLength</a></td><td>
Estimates the length of the output.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_QuotedPrintableEncoder_Flush">Flush</a></td><td>
Encodes the specified input into the output buffer, flushing any internal buffer state as well.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_QuotedPrintableEncoder_Reset">Reset</a></td><td>
Resets the encoder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#quotedprintableencoder-class">Back to Top</a>

## Remarks
Quoted-Printable is an encoding often used in MIME to encode textual content outside of the ASCII range in order to ensure that the text remains intact when sent via 7bit transports such as SMTP.

## See Also


#### Reference
<a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />