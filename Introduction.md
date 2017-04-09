# Introduction

MimeKit and MailKit are popular fully-featured email frameworks for .NET



## Feature Overview
&nbsp;<ul><li>
Security
&nbsp;<ul><li>
SASL Authentication
&nbsp;<ul><li>
Supports the CRAM-MD5, DIGEST-MD5, LOGIN, NTLM, PLAIN, SCRAM-SHA-1, SCRAM-SHA-256, and XOAUTH2 mechanisms.</li></ul></li><li>
Supports S/MIME v3.2.</li><li>
Supports OpenPGP.</li><li>
Supports DKIM-Signatures.</li></ul></li><li>
SMTP Client
&nbsp;<ul><li>
Supports SSL and TLS</li><li>
Supports the STARTTLS, SIZE, DSN, 8BITMIME, PIPELINING, BINARYMIME, and SMTPUTF8 extensions.</li></ul></li><li>
POP3 Client
&nbsp;<ul><li>
Supports SSL and TLS</li><li>
Supports the STLS, UIDL, PIPELINING, UTF8, and LANG extensions.</li></ul></li><li>
IMAP Client
&nbsp;<ul><li>
Supports SSL and TLS</li><li>
Supports the ACL, QUOTA, LITERAL+, IDLE, NAMESPACE, ID, CHILDREN, LOGINDISABLED, STARTTLS, MULTIAPPEND, UNSELECT, UIDPLUS, CONDSTORE, ESEARCH, SASL-ID, COMPRESS, WITHIN, ENABLE, QRESYNC, SORT, THREAD, ESORT, METADATA, FILTERS, LIST-STATUS, SORT=DISPLAY, SPECIAL-USE, CREATE-SPECIAL-USE, SEARCH=FUZZY, MOVE, UTF8=ACCEPT, UTF8=ONLY, LITERAL-, APPENDLIMIT, XLIST, and the Google Mail extensions.</li></ul></li><li>
MIME Parser
&nbsp;<ul><li>
Flexible: allows overriding default classes for any MIME-type.</li><li>
High performance: faster than any other .NET MIME parser on the market. Rivals the performance of even the fastest C++ parsers.</li><li>
Robust: handles a wide variety of broken MIME formatting with ease.</li></ul></li><li>
All API's that might block allow canellation via <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>.</li><li>
All API's that perform I/O have async variants.</li><li>
Client-side sorting and threading of messages.</li><li>
Supports .NET 4.0, .NET 4.5, .NETStandard 1.3, Xamarin.Android, Xamarin.iOS, Windows Phone 8.1, and more.</li></ul>

## History

As a developer and user of email clients, I had come to realize that the vast majority of email client (and server) software had less-than-satisfactory MIME implementations. More often than not these email clients created broken MIME messages and/or would incorrectly try to parse a MIME message thus subtracting from the full benefits that MIME was meant to provide. MimeKit is meant to address this issue by following the MIME specification as closely as possible while also providing programmers with an extremely easy to use high-level API.


This led me, at first, to implement another MIME parser library called <a href="http://spruce.sourceforge.net/gmime">GMime</a> which was implemented in C and later added a C# binding called GMime-Sharp.


Now that I typically find myself working in C# rather than lower level languages like C, I decided to begin writing a new parser in C# which would not depend on GMime. This would also allow me to have more flexibility in that I'd be able use Generics and create a more .NET-compliant API.



## Performance

While mainstream beliefs may suggest that C# can never be as fast as C, it turns out that with a bit of creative parser design and a few clever optimizations [<a href="http://jeffreystedfast.blogspot.com/2013/09/optimization-tips-tricks-used-by.html">1</a>][<a href="http://jeffreystedfast.blogspot.com/2013/10/optimization-tips-tricks-used-by.html">2</a>], MimeKit's performance is actually <a href="http://jeffreystedfast.blogspot.com/2014/03/gmime-gets-speed-boost.html">on par with GMime</a>.


Since GMime is pretty well-known as a high-performance native MIME parser and MimeKit more-or-less matches GMime's performance, it stands to reason that MimeKit is likely unsurpassed in performance in the .NET MIME parser space.


For a comparison, as I <a href="http://jeffreystedfast.blogspot.com/2013/10/optimization-tips-tricks-used-by.html">blogged here</a> (I have since optimized MimeKit by at least another 30%), MimeKit is more than 25x faster than OpenPOP.NET, 75x faster than SharpMimeTools, and 65x faster than regex-based parsers. Even the commercial MIME parser offerings such as LimiLabs' Mail.dll and NewtonIdeas' Mime4Net cannot even come close to matching MimeKit's performance (they are both orders of magnitude slower than MimeKit).



## Donate

MimeKit and MailKit are personal open source projects that I have put thousands of hours into perfecting by continuously improving the API based on feedback from developers like yourself, writing documentation, and optimizing with the goal of making them not only the very best email framework for .NET, but the best email framework for any programming language. I need your help to achieve this.


If MimeKit and/or MailKit have been helpful to you, please consider donating. Your contributions will be greatly appreciated.

<p><a href="http://www.pledgie.com/campaigns/29300" target="_blank"><img src="http://www.pledgie.com/campaigns/29300.png?skin_name=chrome" alt="Click here to lend your support to MimeKit and MailKit by making a donation via pledgie.com!" border="0" /></a></p>

## See Also


#### Other Resources
<a href="Getting Started">Getting Started</a><br />