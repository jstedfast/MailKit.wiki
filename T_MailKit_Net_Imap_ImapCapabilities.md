# ImapCapabilities Enumeration
 

Capabilities supported by an IMAP server.

**Namespace:**&nbsp;<a href="N_MailKit_Net_Imap">MailKit.Net.Imap</a><br />**Assembly:**&nbsp;MailKit (in MailKit.dll) Version: 1.14.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ImapCapabilities
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.None">**None**</td><td>0</td><td>The server does not support any additional extensions.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.IMAP4">**IMAP4**</td><td>1</td><td>The server implements the core IMAP4 commands.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.IMAP4rev1">**IMAP4rev1**</td><td>2</td><td>The server implements the core IMAP4rev1 commands.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Status">**Status**</td><td>4</td><td>The server supports the `STATUS` command.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Acl">**Acl**</td><td>8</td><td>The server supports the ACL extension defined in <a href="https://tools.ietf.org/html/rfc2086">rfc2086</a> and <a href="https://tools.ietf.org/html/rfc4314">rfc4314</a>.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Quota">**Quota**</td><td>16</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2087">QUOTA</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.LiteralPlus">**LiteralPlus**</td><td>32</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2088">LITERAL+</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Idle">**Idle**</td><td>64</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2177">IDLE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.MailboxReferrals">**MailboxReferrals**</td><td>128</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2193">MAILBOX-REFERRALS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.LoginReferrals">**LoginReferrals**</td><td>256</td><td>the server supports the <a href="https://tools.ietf.org/html/rfc2221">LOGIN-REFERRALS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Namespace">**Namespace**</td><td>512</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2342">NAMESPACE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Id">**Id**</td><td>1024</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc2971">ID</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Children">**Children**</td><td>2048</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3348">CHILDREN</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.LoginDisabled">**LoginDisabled**</td><td>4096</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3501">LOGINDISABLED</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.StartTLS">**StartTLS**</td><td>8192</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3501">STARTTLS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.MultiAppend">**MultiAppend**</td><td>16384</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3502">MULTIAPPEND</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Binary">**Binary**</td><td>32768</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3516">BINARY</a> content extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Unselect">**Unselect**</td><td>65536</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc3691">UNSELECT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.UidPlus">**UidPlus**</td><td>131072</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc4315">UIDPLUS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Catenate">**Catenate**</td><td>262144</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc4469">CATENATE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.CondStore">**CondStore**</td><td>524288</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc4551">CONDSTORE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.ESearch">**ESearch**</td><td>1048576</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc4731">ESEARCH</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.SaslIR">**SaslIR**</td><td>2097152</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc4959">SASL-IR</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Compress">**Compress**</td><td>4194304</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc4978">COMPRESS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Within">**Within**</td><td>8388608</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5032">WITHIN</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Enable">**Enable**</td><td>16777216</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5161">ENABLE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.QuickResync">**QuickResync**</td><td>33554432</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5162">QRESYNC</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.SearchResults">**SearchResults**</td><td>67108864</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5182">SEARCHRES</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Sort">**Sort**</td><td>134217728</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5256">SORT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Thread">**Thread**</td><td>268435456</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5256">THREAD</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.ListExtended">**ListExtended**</td><td>536870912</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5258">LIST-EXTENDED</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Convert">**Convert**</td><td>1073741824</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5259">CONVERT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Language">**Language**</td><td>2147483648</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5255">LANGUAGE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.I18NLevel">**I18NLevel**</td><td>4294967296</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5255">I18NLEVEL</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.ESort">**ESort**</td><td>8589934592</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5267">ESORT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Context">**Context**</td><td>17179869184</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5267">CONTEXT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Metadata">**Metadata**</td><td>34359738368</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5464">METADATA</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Notify">**Notify**</td><td>68719476736</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5465">NOTIFY</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Filters">**Filters**</td><td>137438953472</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5466">FILTERS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.ListStatus">**ListStatus**</td><td>274877906944</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5819">LIST-STATUS</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.SortDisplay">**SortDisplay**</td><td>549755813888</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc5957">SORT=DISPLAY</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.CreateSpecialUse">**CreateSpecialUse**</td><td>1099511627776</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6154">CREATE-SPECIAL-USE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.SpecialUse">**SpecialUse**</td><td>2199023255552</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6154">SPECIAL-USE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.FuzzySearch">**FuzzySearch**</td><td>4398046511104</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6203">SEARCH=FUZZY</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.MultiSearch">**MultiSearch**</td><td>8796093022208</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6237">MULTISEARCH</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.Move">**Move**</td><td>17592186044416</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6851">MOVE</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.UTF8Accept">**UTF8Accept**</td><td>35184372088832</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6855">UTF8=ACCEPT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.UTF8Only">**UTF8Only**</td><td>70368744177664</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc6855">UTF8=ONLY</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.LiteralMinus">**LiteralMinus**</td><td>140737488355328</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc7888">LITERAL-</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.AppendLimit">**AppendLimit**</td><td>281474976710656</td><td>The server supports the <a href="https://tools.ietf.org/html/rfc7889">APPENDLIMIT</a> extension.</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.XList">**XList**</td><td>1125899906842624</td><td>The server supports the <a href="https://developers.google.com/gmail/imap_extensions">XLIST</a> extension (GMail).</td></tr><tr><td /><td target="F:MailKit.Net.Imap.ImapCapabilities.GMailExt1">**GMailExt1**</td><td>2251799813685248</td><td>The server supports the <a href="https://developers.google.com/gmail/imap_extensions">X-GM-EXT1</a> extension (GMail).</td></tr></table>

## Remarks
Capabilities are read as part of the response to the `CAPABILITY` command that is issued during the connection and authentication phases of the <a href="T_MailKit_Net_Imap_ImapClient">ImapClient</a>.

## Examples

**C#**<br />
``` C#
public static void Capabilities ()
{
    using (var client = new ImapClient ()) {
        client.Connect ("imap.gmail.com", 993, SecureSocketOptions.SslOnConnect);

        var mechanisms = string.Join (", ", client.AuthenticationMechanisms);
        Console.WriteLine ("The IMAP server supports the following SASL authentication mechanisms: {0}", mechanisms);

        client.Authenticate ("username", "password");

        if (client.Capabilities.HasFlag (ImapCapabilities.Id)) {
            var clientImplementation = new ImapImplementation { Name = "MailKit", Version = "1.0" };
            var serverImplementation = client.Identify (clientImplementation);

            Console.WriteLine ("Server implementation details:");
            foreach (var property in serverImplementation.Properties)
                Console.WriteLine ("  {0} = {1}", property.Key, property.Value);
        }

        if (client.Capabilities.HasFlag (ImapCapabilities.Acl)) {
            Console.WriteLine ("The IMAP server supports Access Control Lists.");

            Console.WriteLine ("The IMAP server supports the following access rights: {0}", client.Rights);

            Console.WriteLine ("The Inbox has the following access controls:");
            var acl = client.Inbox.GetAccessControlList ();
            foreach (var ac in acl)
                Console.WriteLine ("  {0} = {1}", ac.Name, ac.Rights);

            var myRights = client.Inbox.GetMyAccessRights ();
            Console.WriteLine ("Your current rights for the Inbox folder are: {0}", myRights);
        }

        if (client.Capabilities.HasFlag (ImapCapabilities.Quota)) {
            Console.WriteLine ("The IMAP server supports quotas.");

            Console.WriteLine ("The current quota for the Inbox is:");
            var quota = client.Inbox.GetQuota ();

            if (quota.StorageLimit.HasValue && quota.StorageLimit.Value)
                Console.WriteLine ("  Limited by storage space. Using {0} out of {1} bytes.", quota.CurrentStorageSize.Value, quota.StorageLimit.Value);

            if (quota.MessageLimit.HasValue && quota.MessageLimit.Value)
                Console.WriteLine ("  Limited by the number of messages. Using {0} out of {1} bytes.", quota.CurrentMessageCount.Value, quota.MessageLimit.Value);

            Console.WriteLine ("The quota root is: {0}", quota.QuotaRoot);
        }

        if (client.Capabilities.HasFlag (ImapCapabilities.Thread)) {
            if (client.ThreadingAlgorithms.Contains (ThreadingAlgorithm.OrderedSubject))
                Console.WriteLine ("The IMAP server supports threading by subject.");
            if (client.ThreadingAlgorithms.Contains (ThreadingAlgorithm.References))
                Console.WriteLine ("The IMAP server supports threading by references.");
        }

        client.Disconnect (true);
    }
}
```


## See Also


#### Reference
<a href="N_MailKit_Net_Imap">MailKit.Net.Imap Namespace</a><br />