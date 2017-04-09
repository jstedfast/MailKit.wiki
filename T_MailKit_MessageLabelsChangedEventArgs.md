# MessageLabelsChangedEventArgs Class
 

Event args for the <a href="E_MailKit_IMailFolder_MessageLabelsChanged">MessageLabelsChanged</a> event.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_MailKit_MessageEventArgs">MailKit.MessageEventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MailKit.MessageLabelsChangedEventArgs<br />
**Namespace:**&nbsp;<a href="N_MailKit">MailKit</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class MessageLabelsChangedEventArgs : MessageEventArgs
```

The MessageLabelsChangedEventArgs type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageLabelsChangedEventArgs__ctor_2">MessageLabelsChangedEventArgs(Int32, IList(String))</a></td><td>
Initializes a new instance of the MessageLabelsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageLabelsChangedEventArgs__ctor">MessageLabelsChangedEventArgs(Int32, UniqueId, IList(String))</a></td><td>
Initializes a new instance of the MessageLabelsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageLabelsChangedEventArgs__ctor_3">MessageLabelsChangedEventArgs(Int32, IList(String), UInt64)</a></td><td>
Initializes a new instance of the MessageLabelsChangedEventArgs class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MessageLabelsChangedEventArgs__ctor_1">MessageLabelsChangedEventArgs(Int32, UniqueId, IList(String), UInt64)</a></td><td>
Initializes a new instance of the MessageLabelsChangedEventArgs class.</td></tr></table>&nbsp;
<a href="#messagelabelschangedeventargs-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageEventArgs_Index">Index</a></td><td>
Gets the index of the message that changed.
 (Inherited from <a href="T_MailKit_MessageEventArgs">MessageEventArgs</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageLabelsChangedEventArgs_Labels">Labels</a></td><td>
Gets the updated labels.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageLabelsChangedEventArgs_ModSeq">ModSeq</a></td><td>
Gets the updated mod-sequence value of the message, if available.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MessageLabelsChangedEventArgs_UniqueId">UniqueId</a></td><td>
Gets the unique ID of the message that changed, if available.</td></tr></table>&nbsp;
<a href="#messagelabelschangedeventargs-class">Back to Top</a>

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
<a href="#messagelabelschangedeventargs-class">Back to Top</a>

## Remarks
Event args for the <a href="E_MailKit_IMailFolder_MessageLabelsChanged">MessageLabelsChanged</a> event.

## See Also


#### Reference
<a href="N_MailKit">MailKit Namespace</a><br />