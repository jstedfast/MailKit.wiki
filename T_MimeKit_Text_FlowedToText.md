# FlowedToText Class
 

A flowed text to text converter.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MimeKit_Text_TextConverter">MimeKit.Text.TextConverter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MimeKit.Text.FlowedToText<br />
**Namespace:**&nbsp;<a href="N_MimeKit_Text">MimeKit.Text</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public class FlowedToText : TextConverter
```

The FlowedToText type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_FlowedToText__ctor">FlowedToText</a></td><td>
Initializes a new instance of the FlowedToText class.</td></tr></table>&nbsp;
<a href="#flowedtotext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToText_DeleteSpace">DeleteSpace</a></td><td>
Get or set whether the trailing space on a wrapped line should be deleted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_DetectEncodingFromByteOrderMark">DetectEncodingFromByteOrderMark</a></td><td>
Get or set whether the encoding of the input is detected from the byte order mark or determined by the <a href="P_MimeKit_Text_TextConverter_InputEncoding">InputEncoding</a> property.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToText_Footer">Footer</a></td><td>
Get or set the text that will be appended to the end of the output.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToText_Header">Header</a></td><td>
Get or set text that will be prepended to the beginning of the output.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_InputEncoding">InputEncoding</a></td><td>
Get or set the input encoding.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToText_InputFormat">InputFormat</a></td><td>
Get the input format.
 (Overrides <a href="P_MimeKit_Text_TextConverter_InputFormat">TextConverter.InputFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_InputStreamBufferSize">InputStreamBufferSize</a></td><td>
Get or set the size of the input stream buffer.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_OutputEncoding">OutputEncoding</a></td><td>
Get or set the output encoding.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_FlowedToText_OutputFormat">OutputFormat</a></td><td>
Get the output format.
 (Overrides <a href="P_MimeKit_Text_TextConverter_OutputFormat">TextConverter.OutputFormat</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Text_TextConverter_OutputStreamBufferSize">OutputStreamBufferSize</a></td><td>
Get or set the size of the output stream buffer.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr></table>&nbsp;
<a href="#flowedtotext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MimeKit_Text_TextConverter_Convert_4">Convert(String)</a></td><td>
Convert text from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a>.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_FlowedToText_Convert">Convert(TextReader, TextWriter)</a></td><td>
Convert the contents of *reader* from the <a href="P_MimeKit_Text_FlowedToText_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_FlowedToText_OutputFormat">OutputFormat</a> and uses the *writer* to write the resulting text.
 (Overrides <a href="M_MimeKit_Text_TextConverter_Convert_3">TextConverter.Convert(TextReader, TextWriter)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_TextConverter_Convert">Convert(Stream, Stream)</a></td><td>
Convert the contents of *source* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and writes the resulting text to *destination*.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_TextConverter_Convert_1">Convert(Stream, TextWriter)</a></td><td>
Convert the contents of *source* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and uses the *writer* to write the resulting text.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Text_TextConverter_Convert_2">Convert(TextReader, Stream)</a></td><td>
Convert the contents of *reader* from the <a href="P_MimeKit_Text_TextConverter_InputFormat">InputFormat</a> to the <a href="P_MimeKit_Text_TextConverter_OutputFormat">OutputFormat</a> and writes the resulting text to *destination*.
 (Inherited from <a href="T_MimeKit_Text_TextConverter">TextConverter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#flowedtotext-class">Back to Top</a>

## Remarks
Unwraps the flowed text format described in rfc3676.

## See Also


#### Reference
<a href="N_MimeKit_Text">MimeKit.Text Namespace</a><br />