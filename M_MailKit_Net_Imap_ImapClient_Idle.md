# ImapClient.Idle Method 
 

Toggle the <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> into the IDLE state.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
public void Idle(
	CancellationToken doneToken,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>doneToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token used to return to the non-idle state.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*doneToken* must be cancellable (i.e. <a href="http://msdn2.microsoft.com/en-us/library/dd780763" target="_blank">None</a> cannot be used).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> has been disposed.</td></tr><tr><td><a href="T_MailKit_ServiceNotConnectedException">ServiceNotConnectedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not connected.</td></tr><tr><td><a href="T_MailKit_ServiceNotAuthenticatedException">ServiceNotAuthenticatedException</a></td><td>The <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a> is not authenticated.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>A <a href="T_MailKit_Net_Imap_ImapFolder">ImapFolder</a> has not been opened.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>The IMAP server does not support the IDLE extension.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurred.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapCommandException">ImapCommandException</a></td><td>The server replied to the IDLE command with a NO or BAD response.</td></tr><tr><td><a href="T_MailKit_Net_Imap_ImapProtocolException">ImapProtocolException</a></td><td>The server responded with an unexpected token.</td></tr></table>

## Remarks

When a client enters the IDLE state, the IMAP server will send events to the client as they occur on the selected folder. These events may include notifications of new messages arriving, expunge notifications, flag changes, etc.

Due to the nature of the IDLE command, a folder must be selected before a client can enter into the IDLE state. This can be done by opening a folder using <a href="M_MailKit_MailFolder_Open">Open(FolderAccess, CancellationToken)</a> or any of the other variants.

While the IDLE command is running, no other commands may be issued until the *doneToken* is cancelled.
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>It is especially important to cancel the *doneToken* before cancelling the *cancellationToken* when using SSL or TLS due to the fact that <a href="http://msdn2.microsoft.com/en-us/library/d50tfa1c" target="_blank">SslStream</a> cannot be polled.</td></tr></table>

## Examples

**C#**<br />
``` C#
using System;
using System.Net;
using System.Linq;
using System.Threading;
using System.Collections.Generic;

using MailKit.Net.Imap;
using MailKit;

namespace ImapIdleExample {
    class Program
    {
        public static void Main (string[] args)
        {
            using (var client = new ImapClient (new ProtocolLogger (Console.OpenStandardError ()))) {
                client.Connect ("imap.gmail.com", 993, true);

                // Remove the XOAUTH2 authentication mechanism since we don't have an OAuth2 token.
                client.AuthenticationMechanisms.Remove ("XOAUTH2");

                client.Authenticate ("username@gmail.com", "password");

                client.Inbox.Open (FolderAccess.ReadOnly);

                // Get the summary information of all of the messages (suitable for displaying in a message list).
                var messages = client.Inbox.Fetch (0, -1, MessageSummaryItems.Full | MessageSummaryItems.UniqueId).ToList ();

                // Keep track of messages being expunged so that when the CountChanged event fires, we can tell if it's
                // because new messages have arrived vs messages being removed (or some combination of the two).
                client.Inbox.MessageExpunged += (sender, e) => {
                    var folder = (ImapFolder) sender;

                    if (e.Index < messages.Count) {
                        var message = messages[e.Index];

                        Console.WriteLine ("{0}: expunged message {1}: Subject: {2}", folder, e.Index, message.Envelope.Subject);

                        // Note: If you are keeping a local cache of message information
                        // (e.g. MessageSummary data) for the folder, then you'll need
                        // to remove the message at e.Index.
                        messages.RemoveAt (e.Index);
                    } else {
                        Console.WriteLine ("{0}: expunged message {1}: Unknown message.", folder, e.Index);
                    }
                };

                // Keep track of changes to the number of messages in the folder (this is how we'll tell if new messages have arrived).
                client.Inbox.CountChanged += (sender, e) => {
                    // Note: the CountChanged event will fire when new messages arrive in the folder and/or when messages are expunged.
                    var folder = (ImapFolder) sender;

                    Console.WriteLine ("The number of messages in {0} has changed.", folder);

                    // Note: because we are keeping track of the MessageExpunged event and updating our
                    // 'messages' list, we know that if we get a CountChanged event and folder.Count is
                    // larger than messages.Count, then it means that new messages have arrived.
                    if (folder.Count > messages.Count) {
                        Console.WriteLine ("{0} new messages have arrived.", folder.Count - messages.Count);

                        // Note: your first instict may be to fetch these new messages now, but you cannot do
                        // that in an event handler (the ImapFolder is not re-entrant).
                        //
                        // If this code had access to the 'done' CancellationTokenSource (see below), it could
                        // cancel that to cause the IDLE loop to end.
                    }
                };

                // Keep track of flag changes.
                client.Inbox.MessageFlagsChanged += (sender, e) => {
                    var folder = (ImapFolder) sender;

                    Console.WriteLine ("{0}: flags for message {1} have changed to: {2}.", folder, e.Index, e.Flags);
                };

                Console.WriteLine ("Hit any key to end the IDLE loop.");
                using (var done = new CancellationTokenSource ()) {
                    // Note: when the 'done' CancellationTokenSource is cancelled, it ends to IDLE loop.
                    var thread = new Thread (IdleLoop);

                    thread.Start (new IdleState (client, done.Token));

                    Console.ReadKey ();
                    done.Cancel ();
                    thread.Join ();
                }

                if (client.Inbox.Count > messages.Count) {
                    Console.WriteLine ("The new messages that arrived during IDLE are:");
                    foreach (var message in client.Inbox.Fetch (messages.Count, -1, MessageSummaryItems.Full | MessageSummaryItems.UniqueId))
                        Console.WriteLine ("Subject: {0}", message.Envelope.Subject);
                }

                client.Disconnect (true);
            }
        }

        class IdleState
        {
            readonly object mutex = new object ();
            CancellationTokenSource timeout;

            /// <summary>
            /// Get the cancellation token.
            /// </summary>
            /// <remarks>
            /// <para>The cancellation token is the brute-force approach to cancelling the IDLE and/or NOOP command.</para>
            /// <para>Using the cancellation token will typically drop the connection to the server and so should
            /// not be used unless the client is in the process of shutting down or otherwise needs to
            /// immediately abort communication with the server.</para>
            /// </remarks>
            /// <value>The cancellation token.</value>
            public CancellationToken CancellationToken { get; private set; }

            /// <summary>
            /// Get the done token.
            /// </summary>
            /// <remarks>
            /// <para>The done token tells the <see cref="Program.IdleLoop"/> that the user has requested to end the loop.</para>
            /// <para>When the done token is cancelled, the <see cref="Program.IdleLoop"/> will gracefully come to an end by
            /// cancelling the timeout and then breaking out of the loop.</para>
            /// </remarks>
            /// <value>The done token.</value>
            public CancellationToken DoneToken { get; private set; }

            /// <summary>
            /// Get the IMAP client.
            /// </summary>
            /// <value>The IMAP client.</value>
            public ImapClient Client { get; private set; }

            /// <summary>
            /// Check whether or not either of the CancellationToken's have been cancelled.
            /// </summary>
            /// <value><c>true</c> if cancellation was requested; otherwise, <c>false</c>.</value>
            public bool IsCancellationRequested {
                get {
                    return CancellationToken.IsCancellationRequested || DoneToken.IsCancellationRequested;
                }
            }

            /// <summary>
            /// Initializes a new instance of the <see cref="IdleState"/> class.
            /// </summary>
            /// <param name="client">The IMAP client.</param>
            /// <param name="doneToken">The user-controlled 'done' token.</param>
            /// <param name="cancellationToken">The brute-force cancellation token.</param>
            public IdleState (ImapClient client, CancellationToken doneToken, CancellationToken cancellationToken = default (CancellationToken))
            {
                CancellationToken = cancellationToken;
                DoneToken = doneToken;
                Client = client;

                // When the user hits a key, end the current timeout as well
                doneToken.Register (CancelTimeout);
            }

            /// <summary>
            /// Cancel the timeout token source, forcing ImapClient.Idle() to gracefully exit.
            /// </summary>
            void CancelTimeout ()
            {
                lock (mutex) {
                    if (timeout != null)
                        timeout.Cancel ();
                }
            }

            /// <summary>
            /// Set the timeout source.
            /// </summary>
            /// <param name="source">The timeout source.</param>
            public void SetTimeoutSource (CancellationTokenSource source)
            {
                lock (mutex) {
                    timeout = source;

                    if (timeout != null && IsCancellationRequested)
                        timeout.Cancel ();
                }
            }
        }

        static void IdleLoop (object state)
        {
            var idle = (IdleState) state;

            lock (idle.Client.SyncRoot) {
                // Note: since the IMAP server will drop the connection after 30 minutes, we must loop sending IDLE commands that
                // last ~29 minutes or until the user has requested that they do not want to IDLE anymore.
                //
                // For GMail, we use a 9 minute interval because they do not seem to keep the connection alive for more than ~10 minutes.
                while (!idle.IsCancellationRequested) {
                    // Note: Starting with .NET 4.5, you can make this simpler by using the CancellationTokenSource .ctor that
                    // takes a TimeSpan argument, thus eliminating the need to create a timer.
                    using (var timeout = new CancellationTokenSource ()) {
                        using (var timer = new System.Timers.Timer (9 * 60 * 1000)) {
                            // End the IDLE command when the timer expires.
                            timer.Elapsed += (sender, e) => timeout.Cancel ();
                            timer.AutoReset = false;
                            timer.Enabled = true;

                            try {
                                // We set the timeout source so that if the idle.DoneToken is cancelled, it can cancel the timeout
                                idle.SetTimeoutSource (timeout);

                                if (idle.Client.Capabilities.HasFlag (ImapCapabilities.Idle)) {
                                    // The Idle() method will not return until the timeout has elapsed or idle.CancellationToken is cancelled
                                    idle.Client.Idle (timeout.Token, idle.CancellationToken);
                                } else {
                                    // The IMAP server does not support IDLE, so send a NOOP command instead
                                    idle.Client.NoOp (idle.CancellationToken);

                                    // Wait for the timeout to elapse or the cancellation token to be cancelled
                                    WaitHandle.WaitAny (new [] { timeout.Token.WaitHandle, idle.CancellationToken.WaitHandle });
                                }
                            } catch (OperationCanceledException) {
                                // This means that idle.CancellationToken was cancelled, not the DoneToken nor the timeout.
                                break;
                            } catch (ImapProtocolException) {
                                // The IMAP server sent garbage in a response and the ImapClient was unable to deal with it.
                                // This should never happen in practice, but it's probably still a good idea to handle it.
                                //
                                // Note: an ImapProtocolException almost always results in the ImapClient getting disconnected.
                                break;
                            } catch (ImapCommandException) {
                                // The IMAP server responded with "NO" or "BAD" to either the IDLE command or the NOOP command.
                                // This should never happen... but again, we're catching it for the sake of completeness.
                                break;
                            } finally {
                                // We're about to Dispose() the timeout source, so set it to null.
                                idle.SetTimeoutSource (null);
                            }
                        }
                    }
                }
            }
        }
    }
}
```


## See Also


#### Reference
<a href="T_MailKit_Net_Imap_ImapClient">ImapClient Class</a><br /><a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />