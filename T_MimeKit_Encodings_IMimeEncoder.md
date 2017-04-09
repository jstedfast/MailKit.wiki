# IMimeEncoder Interface
 

An interface for incrementally encoding content.

**Namespace:**&nbsp;<a href="N_MimeKit_Encodings">MimeKit.Encodings</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public interface IMimeEncoder
```

The IMimeEncoder type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MimeKit_Encodings_IMimeEncoder_Encoding">Encoding</a></td><td>
Gets the encoding.</td></tr></table>&nbsp;
<a href="#imimeencoder-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeEncoder_Clone">Clone</a></td><td>
Clone the IMimeEncoder with its current state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeEncoder_Encode">Encode</a></td><td>
Encodes the specified input into the output buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeEncoder_EstimateOutputLength">EstimateOutputLength</a></td><td>
Estimates the length of the output.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeEncoder_Flush">Flush</a></td><td>
Encodes the specified input into the output buffer, flushing any internal buffer state as well.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MimeKit_Encodings_IMimeEncoder_Reset">Reset</a></td><td>
Resets the encoder.</td></tr></table>&nbsp;
<a href="#imimeencoder-interface">Back to Top</a>

## Remarks
An interface for incrementally encoding content.

## See Also


#### Reference
<a href="N_MimeKit_Encodings">MimeKit.Encodings Namespace</a><br />