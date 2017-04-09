# IMimeDecoder Interface
 

An interface for incrementally decoding content.

**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public interface IMimeDecoder
```

The IMimeDecoder type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Encodings_IMimeDecoder_Encoding">Encoding</a></td><td>
Gets the encoding.</td></tr></table>&nbsp;
<a href="#imimedecoder-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeDecoder_Clone">Clone</a></td><td>
Clone the IMimeDecoder with its current state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeDecoder_Decode">Decode(Byte*, Int32, Byte*)</a></td><td>
Decodes the specified input into the output buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeDecoder_Decode_1">Decode(Byte[], Int32, Int32, Byte[])</a></td><td>
Decodes the specified input into the output buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeDecoder_EstimateOutputLength">EstimateOutputLength</a></td><td>
Estimates the length of the output.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeDecoder_Reset">Reset</a></td><td>
Resets the decoder.</td></tr></table>&nbsp;
<a href="#imimedecoder-interface">Back to Top</a>

## Remarks
An interface for incrementally decoding content.

## See Also


#### Reference
<a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />