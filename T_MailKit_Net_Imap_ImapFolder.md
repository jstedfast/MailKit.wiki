# ImapFolder Class
 

An IMAP folder.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_MailKit_MailFolder">MailKit.MailFolder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;MailKit.Net.Imap.ImapFolder<br />
**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public class ImapFolder : MailFolder
```

The ImapFolder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder__ctor">ImapFolder</a></td><td>
Initializes a new instance of the ImapFolder class.</td></tr></table>&nbsp;
<a href="#imapfolder-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_AcceptedFlags">AcceptedFlags</a></td><td>
Get the accepted flags.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Access">Access</a></td><td>
Get the read/write access of the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_AppendLimit">AppendLimit</a></td><td>
Get the maximum size of a message that can be appended to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Attributes">Attributes</a></td><td>
Get the folder attributes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Count">Count</a></td><td>
Get the total number of messages in the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_DirectorySeparator">DirectorySeparator</a></td><td>
Get the directory separator.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Exists">Exists</a></td><td>
Get a value indicating whether the folder exists.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_FirstUnread">FirstUnread</a></td><td>
Get the index of the first unread message in the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_FullName">FullName</a></td><td>
Get the full name of the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_HighestModSeq">HighestModSeq</a></td><td>
Get the highest mod-sequence value of all messages in the mailbox.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_IsNamespace">IsNamespace</a></td><td>
Get whether or not the folder is a namespace folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapFolder_IsOpen">IsOpen</a></td><td>
Gets a value indicating whether the folder is currently open.
 (Overrides <a href="P_MailKit_MailFolder_IsOpen">MailFolder.IsOpen</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_IsSubscribed">IsSubscribed</a></td><td>
Get a value indicating whether the folder is subscribed.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Name">Name</a></td><td>
Get the name of the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_ParentFolder">ParentFolder</a></td><td>
Get the parent folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_PermanentFlags">PermanentFlags</a></td><td>
Get the permanent flags.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Recent">Recent</a></td><td>
Get the number of recently added messages in the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_SupportsModSeq">SupportsModSeq</a></td><td>
Get whether or not the folder supports mod-sequences.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_Net_Imap_ImapFolder_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the IMAP server.
 (Overrides <a href="P_MailKit_MailFolder_SyncRoot">MailFolder.SyncRoot</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_UidNext">UidNext</a></td><td>
Get the UID that the folder will assign to the next message that is added.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_UidValidity">UidValidity</a></td><td>
Get the UID validity.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MailKit_MailFolder_Unread">Unread</a></td><td>
Get the number of unread messages in the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr></table>&nbsp;
<a href="#imapfolder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddAccessRights">AddAccessRights</a></td><td>
Add access rights for the specified identity.
 (Overrides <a href="M_MailKit_MailFolder_AddAccessRights">MailFolder.AddAccessRights(String, AccessRights, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddAccessRightsAsync">AddAccessRightsAsync</a></td><td>
Asynchronously add access rights for the specified identity.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_6">AddFlags(IList(Int32), MessageFlags, Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_10">AddFlags(Int32, MessageFlags, Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags">AddFlags(UniqueId, MessageFlags, Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_2">AddFlags(IList(UniqueId), MessageFlags, Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_8">AddFlags(IList(Int32), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_11">AddFlags(Int32, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddFlags_2">AddFlags(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Adds a set of flags to the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_AddFlags_7">MailFolder.AddFlags(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_1">AddFlags(UniqueId, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlags_4">AddFlags(IList(UniqueId), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Add a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddFlags">AddFlags(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Adds a set of flags to the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_AddFlags_3">MailFolder.AddFlags(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddFlags_3">AddFlags(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Adds a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_AddFlags_9">MailFolder.AddFlags(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddFlags_1">AddFlags(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Adds a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_AddFlags_5">MailFolder.AddFlags(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_6">AddFlagsAsync(IList(Int32), MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_10">AddFlagsAsync(Int32, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync">AddFlagsAsync(UniqueId, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_2">AddFlagsAsync(IList(UniqueId), MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_7">AddFlagsAsync(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_8">AddFlagsAsync(IList(Int32), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_11">AddFlagsAsync(Int32, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_1">AddFlagsAsync(UniqueId, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_3">AddFlagsAsync(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_4">AddFlagsAsync(IList(UniqueId), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_9">AddFlagsAsync(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddFlagsAsync_5">AddFlagsAsync(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of flags to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabels_5">AddLabels(Int32, IList(String), Boolean, CancellationToken)</a></td><td>
Add a set of labels to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddLabels_2">AddLabels(IList(Int32), IList(String), Boolean, CancellationToken)</a></td><td>
Add a set of labels to the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_AddLabels_3">MailFolder.AddLabels(IList(Int32), IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabels">AddLabels(UniqueId, IList(String), Boolean, CancellationToken)</a></td><td>
Add a set of labels to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddLabels">AddLabels(IList(UniqueId), IList(String), Boolean, CancellationToken)</a></td><td>
Add a set of labels to the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_AddLabels_1">MailFolder.AddLabels(IList(UniqueId), IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddLabels_3">AddLabels(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Add a set of labels to the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_AddLabels_4">MailFolder.AddLabels(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_AddLabels_1">AddLabels(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Add a set of labels to the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_AddLabels_2">MailFolder.AddLabels(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabelsAsync_3">AddLabelsAsync(IList(Int32), IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of labels to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabelsAsync_5">AddLabelsAsync(Int32, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of labels to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabelsAsync">AddLabelsAsync(UniqueId, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of labels to the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabelsAsync_1">AddLabelsAsync(IList(UniqueId), IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of labels to the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabelsAsync_4">AddLabelsAsync(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of labels to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AddLabelsAsync_2">AddLabelsAsync(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously add a set of labels to the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Append_5">Append(MimeMessage, MessageFlags, CancellationToken, ITransferProgress)</a></td><td>
Append the specified message to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Append_7">Append(IList(MimeMessage), IList(MessageFlags), CancellationToken, ITransferProgress)</a></td><td>
Append the specified messages to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Append_1">Append(FormatOptions, MimeMessage, MessageFlags, CancellationToken, ITransferProgress)</a></td><td>
Appends the specified message to the folder.
 (Overrides <a href="M_MailKit_MailFolder_Append_1">MailFolder.Append(FormatOptions, MimeMessage, MessageFlags, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Append_3">Append(FormatOptions, IList(MimeMessage), IList(MessageFlags), CancellationToken, ITransferProgress)</a></td><td>
Appends the specified messages to the folder.
 (Overrides <a href="M_MailKit_MailFolder_Append_3">MailFolder.Append(FormatOptions, IList(MimeMessage), IList(MessageFlags), CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Append_4">Append(MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)</a></td><td>
Append the specified message to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Append_6">Append(IList(MimeMessage), IList(MessageFlags), IList(DateTimeOffset), CancellationToken, ITransferProgress)</a></td><td>
Append the specified messages to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Append">Append(FormatOptions, MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)</a></td><td>
Appends the specified message to the folder.
 (Overrides <a href="M_MailKit_MailFolder_Append">MailFolder.Append(FormatOptions, MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Append_2">Append(FormatOptions, IList(MimeMessage), IList(MessageFlags), IList(DateTimeOffset), CancellationToken, ITransferProgress)</a></td><td>
Appends the specified messages to the folder.
 (Overrides <a href="M_MailKit_MailFolder_Append_2">MailFolder.Append(FormatOptions, IList(MimeMessage), IList(MessageFlags), IList(DateTimeOffset), CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_5">AppendAsync(MimeMessage, MessageFlags, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified message to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_7">AppendAsync(IList(MimeMessage), IList(MessageFlags), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified messages to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_1">AppendAsync(FormatOptions, MimeMessage, MessageFlags, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified message to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_3">AppendAsync(FormatOptions, IList(MimeMessage), IList(MessageFlags), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified messages to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_4">AppendAsync(MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified message to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_6">AppendAsync(IList(MimeMessage), IList(MessageFlags), IList(DateTimeOffset), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified messages to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync">AppendAsync(FormatOptions, MimeMessage, MessageFlags, DateTimeOffset, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified message to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_AppendAsync_2">AppendAsync(FormatOptions, IList(MimeMessage), IList(MessageFlags), IList(DateTimeOffset), CancellationToken, ITransferProgress)</a></td><td>
Asynchronously append the specified messages to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Check">Check</a></td><td>
Force the server to sync its in-memory state with its disk state.
 (Overrides <a href="M_MailKit_MailFolder_Check">MailFolder.Check(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CheckAsync">CheckAsync</a></td><td>
Asynchronously force the server to flush its state for the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Close">Close</a></td><td>
Closes the folder, optionally expunging the messages marked for deletion.
 (Overrides <a href="M_MailKit_MailFolder_Close">MailFolder.Close(Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CloseAsync">CloseAsync</a></td><td>
Asynchronously close the folder, optionally expunging the messages marked for deletion.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_CommitStream">CommitStream</a></td><td>
Commit a stream returned by <a href="M_MailKit_Net_Imap_ImapFolder_CreateStream">CreateStream(Nullable(UniqueId), String, Int32, Int32)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CopyTo_3">CopyTo(Int32, IMailFolder, CancellationToken)</a></td><td>
Copy the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_CopyTo_1">CopyTo(IList(Int32), IMailFolder, CancellationToken)</a></td><td>
Copies the specified messages to the destination folder.
 (Overrides <a href="M_MailKit_MailFolder_CopyTo_2">MailFolder.CopyTo(IList(Int32), IMailFolder, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CopyTo">CopyTo(UniqueId, IMailFolder, CancellationToken)</a></td><td>
Copy the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_CopyTo">CopyTo(IList(UniqueId), IMailFolder, CancellationToken)</a></td><td>
Copies the specified messages to the destination folder.
 (Overrides <a href="M_MailKit_MailFolder_CopyTo_1">MailFolder.CopyTo(IList(UniqueId), IMailFolder, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CopyToAsync_2">CopyToAsync(IList(Int32), IMailFolder, CancellationToken)</a></td><td>
Asynchronously copy the specified messages to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CopyToAsync_3">CopyToAsync(Int32, IMailFolder, CancellationToken)</a></td><td>
Asynchronously copy the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CopyToAsync">CopyToAsync(UniqueId, IMailFolder, CancellationToken)</a></td><td>
Asynchronously copy the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CopyToAsync_1">CopyToAsync(IList(UniqueId), IMailFolder, CancellationToken)</a></td><td>
Asynchronously copy the specified messages to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Create">Create(String, SpecialFolder, CancellationToken)</a></td><td>
Create a new subfolder with the given name.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Create">Create(String, Boolean, CancellationToken)</a></td><td>
Creates a new subfolder with the given name.
 (Overrides <a href="M_MailKit_MailFolder_Create_1">MailFolder.Create(String, Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Create_1">Create(String, IEnumerable(SpecialFolder), CancellationToken)</a></td><td>
Creates a new subfolder with the given name.
 (Overrides <a href="M_MailKit_MailFolder_Create_2">MailFolder.Create(String, IEnumerable(SpecialFolder), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CreateAsync">CreateAsync(String, SpecialFolder, CancellationToken)</a></td><td>
Asynchronously create a new subfolder with the given name.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CreateAsync_1">CreateAsync(String, Boolean, CancellationToken)</a></td><td>
Asynchronously create a new subfolder with the given name.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_CreateAsync_2">CreateAsync(String, IEnumerable(SpecialFolder), CancellationToken)</a></td><td>
Asynchronously create a new subfolder with the given name.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_CreateStream">CreateStream</a></td><td>
Create a backing stream for use with the GetMessage, GetBodyPart, and GetStream methods.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Delete">Delete</a></td><td>
Deletes the folder on the IMAP server.
 (Overrides <a href="M_MailKit_MailFolder_Delete">MailFolder.Delete(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_DeleteAsync">DeleteAsync</a></td><td>
Asynchronously delete the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Expunge_1">Expunge(CancellationToken)</a></td><td>
Expunges the folder, permanently removing all messages marked for deletion.
 (Overrides <a href="M_MailKit_MailFolder_Expunge_1">MailFolder.Expunge(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Expunge">Expunge(IList(UniqueId), CancellationToken)</a></td><td>
Expunge the specified uids, permanently removing them from the folder.
 (Overrides <a href="M_MailKit_MailFolder_Expunge">MailFolder.Expunge(IList(UniqueId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_ExpungeAsync_1">ExpungeAsync(CancellationToken)</a></td><td>
Asynchronously expunge the folder, permanently removing all messages marked for deletion.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_ExpungeAsync">ExpungeAsync(IList(UniqueId), CancellationToken)</a></td><td>
Asynchronously expunge the specified uids, permanently removing them from the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_8">Fetch(IList(Int32), MessageSummaryItems, CancellationToken)</a></td><td>
Fetches the message summaries for the specified message indexes.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_8">MailFolder.Fetch(IList(Int32), MessageSummaryItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_2">Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a></td><td>
Fetches the message summaries for the specified message UIDs.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_2">MailFolder.Fetch(IList(UniqueId), MessageSummaryItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_6">Fetch(IList(Int32), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message indexes.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_6">MailFolder.Fetch(IList(Int32), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_7">Fetch(IList(Int32), MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message indexes.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_7">MailFolder.Fetch(IList(Int32), MessageSummaryItems, HashSet(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_11">Fetch(IList(Int32), UInt64, MessageSummaryItems, CancellationToken)</a></td><td>
Fetches the message summaries for the specified message indexes that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_11">MailFolder.Fetch(IList(Int32), UInt64, MessageSummaryItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_14">Fetch(Int32, Int32, MessageSummaryItems, CancellationToken)</a></td><td>
Fetches the message summaries for the messages between the two indexes, inclusive.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_14">MailFolder.Fetch(Int32, Int32, MessageSummaryItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch">Fetch(IList(UniqueId), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message UIDs.
 (Overrides <a href="M_MailKit_MailFolder_Fetch">MailFolder.Fetch(IList(UniqueId), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_1">Fetch(IList(UniqueId), MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message UIDs.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_1">MailFolder.Fetch(IList(UniqueId), MessageSummaryItems, HashSet(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_5">Fetch(IList(UniqueId), UInt64, MessageSummaryItems, CancellationToken)</a></td><td>
Fetches the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_5">MailFolder.Fetch(IList(UniqueId), UInt64, MessageSummaryItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_9">Fetch(IList(Int32), UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message indexes that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_9">MailFolder.Fetch(IList(Int32), UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_10">Fetch(IList(Int32), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message indexes that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_10">MailFolder.Fetch(IList(Int32), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_12">Fetch(Int32, Int32, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Fetches the message summaries for the messages between the two indexes, inclusive.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_12">MailFolder.Fetch(Int32, Int32, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_13">Fetch(Int32, Int32, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Fetches the message summaries for the messages between the two indexes, inclusive.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_13">MailFolder.Fetch(Int32, Int32, MessageSummaryItems, HashSet(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_17">Fetch(Int32, Int32, UInt64, MessageSummaryItems, CancellationToken)</a></td><td>
Fetches the message summaries for the messages between the two indexes (inclusive) that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_17">MailFolder.Fetch(Int32, Int32, UInt64, MessageSummaryItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_3">Fetch(IList(UniqueId), UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_3">MailFolder.Fetch(IList(UniqueId), UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_4">Fetch(IList(UniqueId), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Fetches the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_4">MailFolder.Fetch(IList(UniqueId), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_15">Fetch(Int32, Int32, UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Fetches the message summaries for the messages between the two indexes (inclusive) that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_15">MailFolder.Fetch(Int32, Int32, UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Fetch_16">Fetch(Int32, Int32, UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Fetches the message summaries for the messages between the two indexes (inclusive) that have a higher mod-sequence value than the one specified.
 (Overrides <a href="M_MailKit_MailFolder_Fetch_16">MailFolder.Fetch(Int32, Int32, UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_8">FetchAsync(IList(Int32), MessageSummaryItems, CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message indexes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_2">FetchAsync(IList(UniqueId), MessageSummaryItems, CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message UIDs.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_6">FetchAsync(IList(Int32), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message indexes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_7">FetchAsync(IList(Int32), MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message indexes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_11">FetchAsync(IList(Int32), UInt64, MessageSummaryItems, CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message indexes that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_14">FetchAsync(Int32, Int32, MessageSummaryItems, CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the messages between the two indexes, inclusive.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync">FetchAsync(IList(UniqueId), MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message UIDs.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_1">FetchAsync(IList(UniqueId), MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message UIDs.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_5">FetchAsync(IList(UniqueId), UInt64, MessageSummaryItems, CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_9">FetchAsync(IList(Int32), UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message indexes that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_10">FetchAsync(IList(Int32), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message indexes that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_12">FetchAsync(Int32, Int32, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the messages between the two indexes, inclusive.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_13">FetchAsync(Int32, Int32, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the messages between the two indexes, inclusive.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_17">FetchAsync(Int32, Int32, UInt64, MessageSummaryItems, CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the messages between the two indexes (inclusive) that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_3">FetchAsync(IList(UniqueId), UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_4">FetchAsync(IList(UniqueId), UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the specified message UIDs that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_15">FetchAsync(Int32, Int32, UInt64, MessageSummaryItems, HashSet(HeaderId), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the messages between the two indexes (inclusive) that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_FetchAsync_16">FetchAsync(Int32, Int32, UInt64, MessageSummaryItems, HashSet(String), CancellationToken)</a></td><td>
Asynchronously fetch the message summaries for the messages between the two indexes (inclusive) that have a higher mod-sequence value than the one specified.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetAccessControlList">GetAccessControlList</a></td><td>
Get the complete access control list for the folder.
 (Overrides <a href="M_MailKit_MailFolder_GetAccessControlList">MailFolder.GetAccessControlList(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetAccessControlListAsync">GetAccessControlListAsync</a></td><td>
Asynchronously get the complete access control list for the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetAccessRights">GetAccessRights</a></td><td>
Get the access rights for a particular identifier.
 (Overrides <a href="M_MailKit_MailFolder_GetAccessRights">MailFolder.GetAccessRights(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetAccessRightsAsync">GetAccessRightsAsync</a></td><td>
Asynchronously get the access rights for a particular identifier.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_5">GetBodyPart(Int32, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part.
 (Overrides <a href="M_MailKit_MailFolder_GetBodyPart_3">MailFolder.GetBodyPart(Int32, BodyPart, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_7">GetBodyPart(Int32, String, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_1">GetBodyPart(UniqueId, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part.
 (Overrides <a href="M_MailKit_MailFolder_GetBodyPart_1">MailFolder.GetBodyPart(UniqueId, BodyPart, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_3">GetBodyPart(UniqueId, String, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_4">GetBodyPart(Int32, BodyPart, Boolean, CancellationToken, ITransferProgress)</a></td><td> **Obsolete. **
Gets the specified body part.
 (Overrides <a href="M_MailKit_MailFolder_GetBodyPart_2">MailFolder.GetBodyPart(Int32, BodyPart, Boolean, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_6">GetBodyPart(Int32, String, Boolean, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart">GetBodyPart(UniqueId, BodyPart, Boolean, CancellationToken, ITransferProgress)</a></td><td> **Obsolete. **
Gets the specified body part.
 (Overrides <a href="M_MailKit_MailFolder_GetBodyPart">MailFolder.GetBodyPart(UniqueId, BodyPart, Boolean, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetBodyPart_2">GetBodyPart(UniqueId, String, Boolean, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetBodyPartAsync_3">GetBodyPartAsync(Int32, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetBodyPartAsync_1">GetBodyPartAsync(UniqueId, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetBodyPartAsync_2">GetBodyPartAsync(Int32, BodyPart, Boolean, CancellationToken, ITransferProgress)</a></td><td> **Obsolete. **
Asynchronously get the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetBodyPartAsync">GetBodyPartAsync(UniqueId, BodyPart, Boolean, CancellationToken, ITransferProgress)</a></td><td> **Obsolete. **
Asynchronously get the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator for the messages in the folder.
 (Overrides <a href="M_MailKit_MailFolder_GetEnumerator">MailFolder.GetEnumerator()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetHeaders_5">GetHeaders(Int32, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified message headers.
 (Overrides <a href="M_MailKit_MailFolder_GetHeaders_3">MailFolder.GetHeaders(Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetHeaders_2">GetHeaders(UniqueId, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified message headers.
 (Overrides <a href="M_MailKit_MailFolder_GetHeaders_1">MailFolder.GetHeaders(UniqueId, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetHeaders_3">GetHeaders(Int32, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part headers.
 (Overrides <a href="M_MailKit_MailFolder_GetHeaders_2">MailFolder.GetHeaders(Int32, BodyPart, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetHeaders_4">GetHeaders(Int32, String, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part headers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetHeaders">GetHeaders(UniqueId, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part headers.
 (Overrides <a href="M_MailKit_MailFolder_GetHeaders">MailFolder.GetHeaders(UniqueId, BodyPart, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetHeaders_1">GetHeaders(UniqueId, String, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified body part headers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetHeadersAsync_3">GetHeadersAsync(Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified message headers.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetHeadersAsync_1">GetHeadersAsync(UniqueId, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified message headers.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetHeadersAsync_2">GetHeadersAsync(Int32, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified body part headers.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetHeadersAsync">GetHeadersAsync(UniqueId, BodyPart, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified body part headers.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetMessage_1">GetMessage(Int32, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetMessage_1">MailFolder.GetMessage(Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetMessage">GetMessage(UniqueId, CancellationToken, ITransferProgress)</a></td><td>
Gets the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetMessage">MailFolder.GetMessage(UniqueId, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMessageAsync_1">GetMessageAsync(Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMessageAsync">GetMessageAsync(UniqueId, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMetadata_2">GetMetadata(IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetMetadata_1">GetMetadata(MetadataTag, CancellationToken)</a></td><td>
Gets the specified metadata.
 (Overrides <a href="M_MailKit_MailFolder_GetMetadata_1">MailFolder.GetMetadata(MetadataTag, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetMetadata">GetMetadata(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Gets the specified metadata.
 (Overrides <a href="M_MailKit_MailFolder_GetMetadata">MailFolder.GetMetadata(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMetadataAsync_1">GetMetadataAsync(MetadataTag, CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMetadataAsync_2">GetMetadataAsync(IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMetadataAsync">GetMetadataAsync(MetadataOptions, IEnumerable(MetadataTag), CancellationToken)</a></td><td>
Asynchronously gets the specified metadata.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetMyAccessRights">GetMyAccessRights</a></td><td>
Get the access rights for the current authenticated user.
 (Overrides <a href="M_MailKit_MailFolder_GetMyAccessRights">MailFolder.GetMyAccessRights(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetMyAccessRightsAsync">GetMyAccessRightsAsync</a></td><td>
Asynchronously get the access rights for the current authenticated user.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetQuota">GetQuota</a></td><td>
Get the quota information for the folder.
 (Overrides <a href="M_MailKit_MailFolder_GetQuota">MailFolder.GetQuota(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetQuotaAsync">GetQuotaAsync</a></td><td>
Asynchronously get the quota information for the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetStream_5">GetStream(Int32, String, CancellationToken, ITransferProgress)</a></td><td>
Gets a substream of the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetStream_7">MailFolder.GetStream(Int32, String, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetStream_2">GetStream(UniqueId, String, CancellationToken, ITransferProgress)</a></td><td>
Gets a substream of the specified body part.
 (Overrides <a href="M_MailKit_MailFolder_GetStream_3">MailFolder.GetStream(UniqueId, String, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetStream_3">GetStream(Int32, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Gets a substream of the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetStream_5">MailFolder.GetStream(Int32, Int32, Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetStream">GetStream(UniqueId, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Gets a substream of the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetStream_1">MailFolder.GetStream(UniqueId, Int32, Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStream_4">GetStream(Int32, BodyPart, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Get a substream of the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetStream_4">GetStream(Int32, String, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Gets a substream of the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetStream_6">MailFolder.GetStream(Int32, String, Int32, Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStream">GetStream(UniqueId, BodyPart, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Get a substream of the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetStream_1">GetStream(UniqueId, String, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Gets a substream of the specified message.
 (Overrides <a href="M_MailKit_MailFolder_GetStream_2">MailFolder.GetStream(UniqueId, String, Int32, Int32, CancellationToken, ITransferProgress)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_7">GetStreamAsync(Int32, String, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_3">GetStreamAsync(UniqueId, String, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_5">GetStreamAsync(Int32, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_1">GetStreamAsync(UniqueId, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_4">GetStreamAsync(Int32, BodyPart, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_6">GetStreamAsync(Int32, String, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync">GetStreamAsync(UniqueId, BodyPart, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified body part.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetStreamAsync_2">GetStreamAsync(UniqueId, String, Int32, Int32, CancellationToken, ITransferProgress)</a></td><td>
Asynchronously get a substream of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetSubfolder">GetSubfolder</a></td><td>
Gets the specified subfolder.
 (Overrides <a href="M_MailKit_MailFolder_GetSubfolder">MailFolder.GetSubfolder(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetSubfolderAsync">GetSubfolderAsync</a></td><td>
Asynchronously get the specified subfolder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetSubfolders_1">GetSubfolders(Boolean, CancellationToken)</a></td><td>
Get the subfolders.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_GetSubfolders">GetSubfolders(StatusItems, Boolean, CancellationToken)</a></td><td>
Gets the subfolders.
 (Overrides <a href="M_MailKit_MailFolder_GetSubfolders">MailFolder.GetSubfolders(StatusItems, Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetSubfoldersAsync_1">GetSubfoldersAsync(Boolean, CancellationToken)</a></td><td>
Asynchronously get the subfolders.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_GetSubfoldersAsync">GetSubfoldersAsync(StatusItems, Boolean, CancellationToken)</a></td><td>
Asynchronously get the subfolders.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_MoveTo_3">MoveTo(Int32, IMailFolder, CancellationToken)</a></td><td>
Move the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_MoveTo_1">MoveTo(IList(Int32), IMailFolder, CancellationToken)</a></td><td>
Moves the specified messages to the destination folder.
 (Overrides <a href="M_MailKit_MailFolder_MoveTo_2">MailFolder.MoveTo(IList(Int32), IMailFolder, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_MoveTo">MoveTo(UniqueId, IMailFolder, CancellationToken)</a></td><td>
Move the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_MoveTo">MoveTo(IList(UniqueId), IMailFolder, CancellationToken)</a></td><td>
Move the specified messages to the destination folder.
 (Overrides <a href="M_MailKit_MailFolder_MoveTo_1">MailFolder.MoveTo(IList(UniqueId), IMailFolder, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_MoveToAsync_2">MoveToAsync(IList(Int32), IMailFolder, CancellationToken)</a></td><td>
Asynchronously move the specified messages to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_MoveToAsync_3">MoveToAsync(Int32, IMailFolder, CancellationToken)</a></td><td>
Asynchronously move the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_MoveToAsync">MoveToAsync(UniqueId, IMailFolder, CancellationToken)</a></td><td>
Asynchronously move the specified message to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_MoveToAsync_1">MoveToAsync(IList(UniqueId), IMailFolder, CancellationToken)</a></td><td>
Asynchronously move the specified messages to the destination folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnClosed">OnClosed</a></td><td>
Raise the closed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnCountChanged">OnCountChanged</a></td><td>
Raise the count changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnDeleted">OnDeleted</a></td><td>
Raise the deleted event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnHighestModSeqChanged">OnHighestModSeqChanged</a></td><td>
Raise the highest mod-sequence changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnMessageExpunged">OnMessageExpunged</a></td><td>
Raise the message expunged event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnMessageFlagsChanged">OnMessageFlagsChanged</a></td><td>
Raise the message flags changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnMessageLabelsChanged">OnMessageLabelsChanged</a></td><td>
Raise the message labels changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnMessagesArrived">OnMessagesArrived</a></td><td>
Raise the messages arrived event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnMessageSummaryFetched">OnMessageSummaryFetched</a></td><td>
Raise the message summary fetched event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnMessagesVanished">OnMessagesVanished</a></td><td>
Raise the messages vanished event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnModSeqChanged">OnModSeqChanged</a></td><td>
Raise the message mod-sequence changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnOpened">OnOpened</a></td><td>
Raise the opened event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_OnParentFolderRenamed">OnParentFolderRenamed</a></td><td>
Notifies the folder that a parent folder has been renamed.
 (Overrides <a href="M_MailKit_MailFolder_OnParentFolderRenamed">MailFolder.OnParentFolderRenamed()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnRecentChanged">OnRecentChanged</a></td><td>
Raise the recent changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnRenamed">OnRenamed</a></td><td>
Raise the renamed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnSubscribed">OnSubscribed</a></td><td>
Raise the subscribed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnUidValidityChanged">OnUidValidityChanged</a></td><td>
Raise the uid validity changed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_MailKit_MailFolder_OnUnsubscribed">OnUnsubscribed</a></td><td>
Raise the unsubscribed event.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Open">Open(FolderAccess, CancellationToken)</a></td><td>
Opens the folder using the requested folder access.
 (Overrides <a href="M_MailKit_MailFolder_Open">MailFolder.Open(FolderAccess, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Open_1">Open(FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)</a></td><td>
Opens the folder using the requested folder access.
 (Overrides <a href="M_MailKit_MailFolder_Open_1">MailFolder.Open(FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_OpenAsync">OpenAsync(FolderAccess, CancellationToken)</a></td><td>
Asynchronously open the folder using the requested folder access.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_OpenAsync_1">OpenAsync(FolderAccess, UInt32, UInt64, IList(UniqueId), CancellationToken)</a></td><td>
Asynchronously opens the folder using the requested folder access.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveAccess">RemoveAccess</a></td><td>
Remove all access rights for the given identity.
 (Overrides <a href="M_MailKit_MailFolder_RemoveAccess">MailFolder.RemoveAccess(String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveAccessAsync">RemoveAccessAsync</a></td><td>
Asynchronously remove all access rights for the given identity.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveAccessRights">RemoveAccessRights</a></td><td>
Remove access rights for the specified identity.
 (Overrides <a href="M_MailKit_MailFolder_RemoveAccessRights">MailFolder.RemoveAccessRights(String, AccessRights, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveAccessRightsAsync">RemoveAccessRightsAsync</a></td><td>
Asynchronously remove access rights for the specified identity.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_6">RemoveFlags(IList(Int32), MessageFlags, Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_10">RemoveFlags(Int32, MessageFlags, Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags">RemoveFlags(UniqueId, MessageFlags, Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_2">RemoveFlags(IList(UniqueId), MessageFlags, Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_8">RemoveFlags(IList(Int32), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_11">RemoveFlags(Int32, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveFlags_2">RemoveFlags(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Removes a set of flags from the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_RemoveFlags_7">MailFolder.RemoveFlags(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_1">RemoveFlags(UniqueId, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlags_4">RemoveFlags(IList(UniqueId), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveFlags">RemoveFlags(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Removes a set of flags from the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_RemoveFlags_3">MailFolder.RemoveFlags(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveFlags_3">RemoveFlags(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Removes a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_RemoveFlags_9">MailFolder.RemoveFlags(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveFlags_1">RemoveFlags(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Removes a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_RemoveFlags_5">MailFolder.RemoveFlags(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_6">RemoveFlagsAsync(IList(Int32), MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_10">RemoveFlagsAsync(Int32, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync">RemoveFlagsAsync(UniqueId, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_2">RemoveFlagsAsync(IList(UniqueId), MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_7">RemoveFlagsAsync(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_8">RemoveFlagsAsync(IList(Int32), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_11">RemoveFlagsAsync(Int32, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_1">RemoveFlagsAsync(UniqueId, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_3">RemoveFlagsAsync(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_4">RemoveFlagsAsync(IList(UniqueId), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_9">RemoveFlagsAsync(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveFlagsAsync_5">RemoveFlagsAsync(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of flags from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabels_5">RemoveLabels(Int32, IList(String), Boolean, CancellationToken)</a></td><td>
Remove a set of labels from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveLabels_2">RemoveLabels(IList(Int32), IList(String), Boolean, CancellationToken)</a></td><td>
Remove a set of labels from the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_RemoveLabels_3">MailFolder.RemoveLabels(IList(Int32), IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabels">RemoveLabels(UniqueId, IList(String), Boolean, CancellationToken)</a></td><td>
Remove a set of labels from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveLabels">RemoveLabels(IList(UniqueId), IList(String), Boolean, CancellationToken)</a></td><td>
Remove a set of labels from the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_RemoveLabels_1">MailFolder.RemoveLabels(IList(UniqueId), IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveLabels_3">RemoveLabels(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Remove a set of labels from the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_RemoveLabels_4">MailFolder.RemoveLabels(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_RemoveLabels_1">RemoveLabels(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Remove a set of labels from the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_RemoveLabels_2">MailFolder.RemoveLabels(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabelsAsync_3">RemoveLabelsAsync(IList(Int32), IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of labels from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabelsAsync_5">RemoveLabelsAsync(Int32, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of labels from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabelsAsync">RemoveLabelsAsync(UniqueId, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of labels from the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabelsAsync_1">RemoveLabelsAsync(IList(UniqueId), IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of labels from the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabelsAsync_4">RemoveLabelsAsync(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of labels from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RemoveLabelsAsync_2">RemoveLabelsAsync(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously remove a set of labels from the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Rename">Rename</a></td><td>
Renames the folder to exist with a new name under a new parent folder.
 (Overrides <a href="M_MailKit_MailFolder_Rename">MailFolder.Rename(IMailFolder, String, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_RenameAsync">RenameAsync</a></td><td>
Asynchronously rename the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Search_2">Search(String, CancellationToken)</a></td><td>
Searches the folder for messages matching the specified query.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Search_1">Search(SearchQuery, CancellationToken)</a></td><td>
Searches the folder for messages matching the specified query.
 (Overrides <a href="M_MailKit_MailFolder_Search_5">MailFolder.Search(SearchQuery, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Search">Search(SearchOptions, SearchQuery, CancellationToken)</a></td><td>
Searches the folder for messages matching the specified query.
 (Overrides <a href="M_MailKit_MailFolder_Search_1">MailFolder.Search(SearchOptions, SearchQuery, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Search_4">Search(SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Search the folder for messages matching the specified query, returning them in the preferred sort order.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Search_7">Search(IList(UniqueId), SearchQuery, CancellationToken)</a></td><td>
Search the subset of UIDs in the folder for messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Search">Search(SearchOptions, SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Search_3">Search(SearchOptions, IList(UniqueId), SearchQuery, CancellationToken)</a></td><td>
Searches the subset of UIDs in the folder for messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Search_6">Search(IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Search the subset of UIDs in the folder for messages matching the specified query, returning them in the preferred sort order.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Search_2">Search(SearchOptions, IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SearchAsync">SearchAsync(String, CancellationToken)</a></td><td>
Asynchronously searches the folder for messages matching the specified query.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_5">SearchAsync(SearchQuery, CancellationToken)</a></td><td>
Asynchronously search the folder for messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_1">SearchAsync(SearchOptions, SearchQuery, CancellationToken)</a></td><td>
Asynchronously search the folder for messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_4">SearchAsync(SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously search the folder for messages matching the specified query, returning them in the preferred sort order.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_7">SearchAsync(IList(UniqueId), SearchQuery, CancellationToken)</a></td><td>
Asynchronously search the subset of UIDs in the folder for messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync">SearchAsync(SearchOptions, SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously sort messages matching the specified query, returning them in the preferred sort order.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_3">SearchAsync(SearchOptions, IList(UniqueId), SearchQuery, CancellationToken)</a></td><td>
Asynchronously searches the subset of UIDs in the folder for messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_6">SearchAsync(IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously search the subset of UIDs in the folder for messages matching the specified query, returning them in the preferred sort order.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SearchAsync_2">SearchAsync(SearchOptions, IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td> **Obsolete. **
Asynchronously sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetAccessRights">SetAccessRights</a></td><td>
Set the access rights for the specified identity.
 (Overrides <a href="M_MailKit_MailFolder_SetAccessRights">MailFolder.SetAccessRights(String, AccessRights, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetAccessRightsAsync">SetAccessRightsAsync</a></td><td>
Asynchronously set the access rights for the specified identity.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_6">SetFlags(IList(Int32), MessageFlags, Boolean, CancellationToken)</a></td><td>
Set the flags of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_10">SetFlags(Int32, MessageFlags, Boolean, CancellationToken)</a></td><td>
Set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags">SetFlags(UniqueId, MessageFlags, Boolean, CancellationToken)</a></td><td>
Set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_2">SetFlags(IList(UniqueId), MessageFlags, Boolean, CancellationToken)</a></td><td>
Set the flags of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_8">SetFlags(IList(Int32), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Set the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_11">SetFlags(Int32, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetFlags_2">SetFlags(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Sets the flags of the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_SetFlags_7">MailFolder.SetFlags(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_1">SetFlags(UniqueId, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlags_4">SetFlags(IList(UniqueId), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Set the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetFlags">SetFlags(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Sets the flags of the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_SetFlags_3">MailFolder.SetFlags(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetFlags_3">SetFlags(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Sets the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_SetFlags_9">MailFolder.SetFlags(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetFlags_1">SetFlags(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Sets the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_SetFlags_5">MailFolder.SetFlags(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_6">SetFlagsAsync(IList(Int32), MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_10">SetFlagsAsync(Int32, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync">SetFlagsAsync(UniqueId, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_2">SetFlagsAsync(IList(UniqueId), MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_7">SetFlagsAsync(IList(Int32), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_8">SetFlagsAsync(IList(Int32), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_11">SetFlagsAsync(Int32, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_1">SetFlagsAsync(UniqueId, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_3">SetFlagsAsync(IList(UniqueId), MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_4">SetFlagsAsync(IList(UniqueId), UInt64, MessageFlags, Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_9">SetFlagsAsync(IList(Int32), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetFlagsAsync_5">SetFlagsAsync(IList(UniqueId), UInt64, MessageFlags, HashSet(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the flags of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabels_5">SetLabels(Int32, IList(String), Boolean, CancellationToken)</a></td><td>
Set the labels of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetLabels_2">SetLabels(IList(Int32), IList(String), Boolean, CancellationToken)</a></td><td>
Sets the labels of the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_SetLabels_3">MailFolder.SetLabels(IList(Int32), IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabels">SetLabels(UniqueId, IList(String), Boolean, CancellationToken)</a></td><td>
Set the labels of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetLabels">SetLabels(IList(UniqueId), IList(String), Boolean, CancellationToken)</a></td><td>
Set the labels of the specified messages.
 (Overrides <a href="M_MailKit_MailFolder_SetLabels_1">MailFolder.SetLabels(IList(UniqueId), IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetLabels_3">SetLabels(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Set the labels of the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_SetLabels_4">MailFolder.SetLabels(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetLabels_1">SetLabels(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Set the labels of the specified messages only if their mod-sequence value is less than the specified value.
 (Overrides <a href="M_MailKit_MailFolder_SetLabels_2">MailFolder.SetLabels(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabelsAsync_3">SetLabelsAsync(IList(Int32), IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the labels of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabelsAsync_5">SetLabelsAsync(Int32, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the labels of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabelsAsync">SetLabelsAsync(UniqueId, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the labels of the specified message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabelsAsync_1">SetLabelsAsync(IList(UniqueId), IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the labels of the specified messages.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabelsAsync_4">SetLabelsAsync(IList(Int32), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the labels of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetLabelsAsync_2">SetLabelsAsync(IList(UniqueId), UInt64, IList(String), Boolean, CancellationToken)</a></td><td>
Asynchronously set the labels of the specified messages only if their mod-sequence value is less than the specified value.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetMetadata">SetMetadata</a></td><td>
Sets the specified metadata.
 (Overrides <a href="M_MailKit_MailFolder_SetMetadata">MailFolder.SetMetadata(MetadataCollection, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetMetadataAsync">SetMetadataAsync</a></td><td>
Asynchronously sets the specified metadata.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SetQuota">SetQuota</a></td><td>
Set the quota limits for the folder.
 (Overrides <a href="M_MailKit_MailFolder_SetQuota">MailFolder.SetQuota(Nullable(UInt32), Nullable(UInt32), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SetQuotaAsync">SetQuotaAsync</a></td><td>
Asynchronously set the quota limits for the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Sort_2">Sort(String, CancellationToken)</a></td><td>
Sort messages matching the specified query.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Sort_1">Sort(SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Sort messages matching the specified query.
 (Overrides <a href="M_MailKit_MailFolder_Sort_2">MailFolder.Sort(SearchQuery, IList(OrderBy), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Sort">Sort(SearchOptions, SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Sort messages matching the specified query.
 (Overrides <a href="M_MailKit_MailFolder_Sort">MailFolder.Sort(SearchOptions, SearchQuery, IList(OrderBy), CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Sort_3">Sort(IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_Sort_1">Sort(SearchOptions, IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_SortAsync">SortAsync(String, CancellationToken)</a></td><td>
Asynchronously sort messages matching the specified query.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SortAsync_2">SortAsync(SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Asynchronously sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SortAsync">SortAsync(SearchOptions, SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Asynchronously sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SortAsync_3">SortAsync(IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Asynchronously sort messages matching the specified query.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SortAsync_1">SortAsync(SearchOptions, IList(UniqueId), SearchQuery, IList(OrderBy), CancellationToken)</a></td><td>
Asynchronously sort messages matching the specified query, returning the search results in the specified sort order.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Status">Status</a></td><td>
Updates the values of the specified items.
 (Overrides <a href="M_MailKit_MailFolder_Status">MailFolder.Status(StatusItems, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_StatusAsync">StatusAsync</a></td><td>
Asynchronously update the values of the specified items.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Subscribe">Subscribe</a></td><td>
Subscribes the folder.
 (Overrides <a href="M_MailKit_MailFolder_Subscribe">MailFolder.Subscribe(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_SubscribeAsync">SubscribeAsync</a></td><td>
Asynchronously subscribe to the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Thread">Thread(ThreadingAlgorithm, SearchQuery, CancellationToken)</a></td><td>
Threads the messages in the folder that match the search query using the specified threading algorithm.
 (Overrides <a href="M_MailKit_MailFolder_Thread">MailFolder.Thread(ThreadingAlgorithm, SearchQuery, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Thread_1">Thread(IList(UniqueId), ThreadingAlgorithm, SearchQuery, CancellationToken)</a></td><td>
Threads the messages in the folder that match the search query using the specified threading algorithm.
 (Overrides <a href="M_MailKit_MailFolder_Thread_1">MailFolder.Thread(IList(UniqueId), ThreadingAlgorithm, SearchQuery, CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_ThreadAsync">ThreadAsync(ThreadingAlgorithm, SearchQuery, CancellationToken)</a></td><td>
Asynchronously thread the messages in the folder that match the search query using the specified threading algorithm.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_ThreadAsync_1">ThreadAsync(IList(UniqueId), ThreadingAlgorithm, SearchQuery, CancellationToken)</a></td><td>
Asynchronously thread the messages in the folder that match the search query using the specified threading algorithm.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_MailKit_MailFolder">MailFolder</a>.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_Net_Imap_ImapFolder_Unsubscribe">Unsubscribe</a></td><td>
Unsubscribes the folder.
 (Overrides <a href="M_MailKit_MailFolder_Unsubscribe">MailFolder.Unsubscribe(CancellationToken)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MailKit_MailFolder_UnsubscribeAsync">UnsubscribeAsync</a></td><td>
Asynchronously unsubscribe from the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr></table>&nbsp;
<a href="#imapfolder-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_Closed">Closed</a></td><td>
Occurs when the folder is closed.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Code example](media/CodeExample.png "Code example")</td><td><a href="E_MailKit_MailFolder_CountChanged">CountChanged</a></td><td>
Occurs when the message count changes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_Deleted">Deleted</a></td><td>
Occurs when the folder is deleted.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_HighestModSeqChanged">HighestModSeqChanged</a></td><td>
Occurs when the highest mod-sequence changes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Code example](media/CodeExample.png "Code example")</td><td><a href="E_MailKit_MailFolder_MessageExpunged">MessageExpunged</a></td><td>
Occurs when a message is expunged from the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Code example](media/CodeExample.png "Code example")</td><td><a href="E_MailKit_MailFolder_MessageFlagsChanged">MessageFlagsChanged</a></td><td>
Occurs when flags changed on a message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_MessageLabelsChanged">MessageLabelsChanged</a></td><td>
Occurs when labels changed on a message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_MessagesArrived">MessagesArrived</a></td><td>
Occurs when new messages arrive in the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_MessageSummaryFetched">MessageSummaryFetched</a></td><td>
Occurs when a message summary is fetched from the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_MessagesVanished">MessagesVanished</a></td><td>
Occurs when a message vanishes from the folder.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_ModSeqChanged">ModSeqChanged</a></td><td>
Occurs when the mod-sequence changed on a message.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_Opened">Opened</a></td><td>
Occurs when the folder is opened.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_RecentChanged">RecentChanged</a></td><td>
Occurs when the recent message count changes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_Renamed">Renamed</a></td><td>
Occurs when the folder is renamed.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_Subscribed">Subscribed</a></td><td>
Occurs when the folder is subscribed.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_UidValidityChanged">UidValidityChanged</a></td><td>
Occurs when the UID validity changes.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_MailKit_MailFolder_Unsubscribed">Unsubscribed</a></td><td>
Occurs when the folder is unsubscribed.
 (Inherited from <a href="T_MailKit_MailFolder">MailFolder</a>.)</td></tr></table>&nbsp;
<a href="#imapfolder-class">Back to Top</a>

## Remarks
An IMAP folder.

## Examples

**C#**<br />
``` C#
public static void DownloadMessages ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        var uids = client.Inbox.Search (SearchQuery.All);

        foreach (var uid in uids) {
            var message = client.Inbox.GetMessage (uid);

            // write the message to a file
            message.WriteTo (string.Format ("{0}.eml", uid));
        }

        client.Disconnect (true);
    }
}
```


## Examples

**C#**<br />
``` C#
public static void DownloadBodyParts ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        client.Authenticate ("username", "password");

        client.Inbox.Open (FolderAccess.ReadOnly);

        // search for messages where the Subject header contains either "MimeKit" or "MailKit"
        var query = SearchQuery.SubjectContains ("MimeKit").Or (SearchQuery.SubjectContains ("MailKit"));
        var uids = client.Inbox.Search (query);

        // fetch summary information for the search results (we will want the UID and the BODYSTRUCTURE
        // of each message so that we can extract the text body and the attachments)
        var items = client.Inbox.Fetch (uids, MessageSummaryItems.UniqueId | MessageSummaryItems.BodyStructure);

        foreach (var item in items) {
            // determine a directory to save stuff in
            var directory = Path.Combine (baseDirectory, item.UniqueId.ToString ());

            // create the directory
            Directory.CreateDirectory (directory);

            // IMessageSummary.TextBody is a convenience property that finds the 'text/plain' body part for us
            var bodyPart = item.TextBody;

            // download the 'text/plain' body part
            var body = (TextPart) client.Inbox.GetBodyPart (item.UniqueId, bodyPart);

            // TextPart.Text is a convenience property that decodes the content and converts the result to
            // a string for us
            var text = body.Text;

            File.WriteAllText (Path.Combine (directory, "body.txt"), text);

            // now iterate over all of the attachments and save them to disk
            foreach (var attachment in item.Attachments) {
                // download the attachment just like we did with the body
                var entity = client.Inbox.GetBodyPart (item.UniqueId, attachment);

                // attachments can be either message/rfc822 parts or regular MIME parts
                if (entity is MessagePart) {
                    var rfc822 = (MessagePart) entity;

                    var path = Path.Combine (directory, attachment.PartSpecifier + ".eml");

                    rfc822.Message.WriteTo (path);
                } else {
                    var part = (MimePart) entity;

                    // note: it's possible for this to be null, but most will specify a filename
                    var fileName = part.FileName;

                    var path = Path.Combine (directory, fileName);

                    // decode and save the content to a file
                    using (var stream = File.Create (path))
                        part.ContentObject.DecodeTo (stream);
                }
            }
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />