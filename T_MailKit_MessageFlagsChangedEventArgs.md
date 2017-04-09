# MessageFlagsChangedEventArgs Class
 

Event args for the <a href="E_MailKit_IMailFolder_MessageFlagsChanged">MessageFlagsChanged</a> event.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_MessageEventArgs">MailKit.MessageEventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MailKit.MessageFlagsChangedEventArgs<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class MessageFlagsChangedEventArgs : MessageEventArgs
```

The MessageFlagsChangedEventArgs type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor">MessageFlagsChangedEventArgs(Int32, MessageFlags)</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_1">MessageFlagsChangedEventArgs(Int32, MessageFlags, HashSet(String))</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_3">MessageFlagsChangedEventArgs(Int32, MessageFlags, UInt64)</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_4">MessageFlagsChangedEventArgs(Int32, UniqueId, MessageFlags)</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_2">MessageFlagsChangedEventArgs(Int32, MessageFlags, HashSet(String), UInt64)</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_5">MessageFlagsChangedEventArgs(Int32, UniqueId, MessageFlags, HashSet(String))</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_7">MessageFlagsChangedEventArgs(Int32, UniqueId, MessageFlags, UInt64)</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageFlagsChangedEventArgs__ctor_6">MessageFlagsChangedEventArgs(Int32, UniqueId, MessageFlags, HashSet(String), UInt64)</a></td><td>
Initializes a new instance of the MessageFlagsChangedEventArgs class.</td></tr></table>&nbsp;
<a href="#messageflagschangedeventargs-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageFlagsChangedEventArgs_Flags">Flags</a></td><td>
Gets the updated message flags.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageEventArgs_Index">Index</a></td><td>
Gets the index of the message that changed.
 (Inherited from <a href="T_MailKit_MessageEventArgs">MessageEventArgs</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageFlagsChangedEventArgs_ModSeq">ModSeq</a></td><td>
Gets the updated mod-sequence value of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageFlagsChangedEventArgs_UniqueId">UniqueId</a></td><td>
Gets the unique ID of the message that changed, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageFlagsChangedEventArgs_UserFlags">UserFlags</a></td><td>
Gets the updated user-defined message flags.</td></tr></table>&nbsp;
<a href="#messageflagschangedeventargs-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#messageflagschangedeventargs-class">Back to Top</a>

## Remarks
Event args for the <a href="E_MailKit_IMailFolder_MessageFlagsChanged">MessageFlagsChanged</a> event.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />