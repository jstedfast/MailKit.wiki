# MimeMessage.Verify Method (FormatOptions, Header, IDkimPublicKeyLocator, CancellationToken)
 

Verify the specified DKIM-Signature header.

**Namespace:**&nbsp;<a href="N_MimeKit">MimeKit</a><br />**Assembly:**&nbsp;MimeKit (in MimeKit.dll) Version: 1.14.1.0

## Syntax

**C#**<br />
``` C#
public bool Verify(
	FormatOptions options,
	Header dkimSignature,
	IDkimPublicKeyLocator publicKeyLocator,
	CancellationToken cancellationToken = null
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_MimeKit_FormatOptions">MimeKit.FormatOptions</a><br />The formatting options.</dd><dt>dkimSignature</dt><dd>Type: <a href="T_MimeKit_Header">MimeKit.Header</a><br />The DKIM-Signature header.</dd><dt>publicKeyLocator</dt><dd>Type: <a href="T_MimeKit_Cryptography_IDkimPublicKeyLocator">MimeKit.Cryptography.IDkimPublicKeyLocator</a><br />The public key locator service.</dd><dt>cancellationToken (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />The cancellation token.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the DKIM-Signature is valid; otherwise, `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>
*options* is `null`.

-or-

*dkimSignature* is `null`.

-or-

*publicKeyLocator* is `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*dkimSignature* is not a DKIM-Signature header.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>The DKIM-Signature header value is malformed.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hb4a25ka" target="_blank">OperationCanceledException</a></td><td>The operation was canceled via the cancellation token.</td></tr></table>

## Remarks
Verifies the specified DKIM-Signature header.

## Examples

**C#**<br />
``` C#
using System;
using System.IO;
using System.Text;
using System.Threading;
using System.Collections.Generic;

using Heijden.DNS;

using Org.BouncyCastle.Crypto;
using Org.BouncyCastle.OpenSsl;

using MimeKit;
using MimeKit.Cryptography;

namespace DkimVerifier
{
    class DkimPublicKeyLocator : IDkimPublicKeyLocator
    {
        readonly Dictionary<string, AsymmetricKeyParameter> cache;
        readonly Resolver resolver;

        public DkimPublicKeyLocator ()
        {
            cache = new Dictionary<string, AsymmetricKeyParameter> ();

            resolver = new Resolver ("8.8.8.8") {
                TransportType = TransportType.Udp,
                UseCache = true,
                Retries = 3
            };
        }

        AsymmetricKeyParameter DnsLookup (string domain, string selector, CancellationToken cancellationToken)
        {
            var query = selector + "._domainkey." + domain;
            AsymmetricKeyParameter pubkey;

            // checked if we've already fetched this key
            if (cache.TryGetValue (query, out pubkey))
                return pubkey;

            // make a DNS query
            var response = resolver.Query (query, QType.TXT);
            var builder = new StringBuilder ();

            // combine the TXT records into 1 string buffer
            foreach (var record in response.RecordsTXT) {
                foreach (var text in record.TXT)
                    builder.Append (text);
            }

            var txt = builder.ToString ();
            string k = null, p = null;
            int index = 0;

            // parse the response (will look something like: "k=rsa; p=<base64>")
            while (index < txt.Length) {
                while (index < txt.Length && char.IsWhiteSpace (txt[index]))
                    index++;

                if (index == txt.Length)
                    break;

                // find the end of the key
                int startIndex = index;
                while (index < txt.Length && txt[index] != '=')
                    index++;

                if (index == txt.Length)
                    break;

                var key = txt.Substring (startIndex, index - startIndex);

                // skip over the '='
                index++;

                // find the end of the value
                startIndex = index;
                while (index < txt.Length && txt[index] != ';')
                    index++;

                var value = txt.Substring (startIndex, index - startIndex);

                switch (key) {
                case "k": k = value; break;
                case "p": p = value; break;
                }

                // skip over the ';'
                index++;
            }

            if (k != null && p != null) {
                var data = "-----BEGIN PUBLIC KEY-----\r\n" + p + "\r\n-----END PUBLIC KEY-----\r\n";
                var rawData = Encoding.ASCII.GetBytes (data);

                using (var stream = new MemoryStream (rawData, false)) {
                    using (var reader = new StreamReader (stream)) {
                        var pem = new PemReader (reader);

                        pubkey = pem.ReadObject () as AsymmetricKeyParameter;

                        if (pubkey != null) {
                            cache.Add (query, pubkey);

                            return pubkey;
                        }
                    }
                }
            }

            throw new Exception (string.Format ("Failed to look up public key for: {0}", domain));
        }

        public AsymmetricKeyParameter LocatePublicKey (string methods, string domain, string selector, CancellationToken cancellationToken = default (CancellationToken))
        {
            var methodList = methods.Split (new char[] { ':' }, StringSplitOptions.RemoveEmptyEntries);
            for (int i = 0; i < methodList.Length; i++) {
                if (methodList[i] == "dns/txt")
                    return DnsLookup (domain, selector, cancellationToken);
            }

            throw new NotSupportedException (string.Format ("{0} does not include any suported lookup methods.", methods));
        }
    }

    class Program
    {
        public static void Main(string[] args)
        {
            if (args.Length == 0) {
                Help ();
                return;
            }

            for (int i = 0; i < args.Length; i++) {
                if (args[i] == "--help") {
                    Help ();
                    return;
                }
            }

            var locator = new DkimPublicKeyLocator ();

            for (int i = 0; i < args.Length; i++) {
                if (!File.Exists (args[i])) {
                    Console.Error.WriteLine ("{0}: No such file.", args[i]);
                    continue;
                }

                Console.Write ("{0} -> ", args[i]);

                var message = MimeMessage.Load (args[i]);
                var index = message.Headers.IndexOf (HeaderId.DkimSignature);

                if (index == -1) {
                    Console.WriteLine ("NO SIGNATURE");
                    continue;
                }

                var dkim = message.Headers[index];

                if (message.Verify (dkim, locator)) {
                    // the DKIM-Signature header is valid!
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine ("VALID");
                    Console.ResetColor ();
                } else {
                    // the DKIM-Signature is invalid!
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine ("INVALID");
                    Console.ResetColor ();
                }
            }
        }

        static void Help ()
        {
            Console.WriteLine ("Usage is: DkimVerifier [options] [messages]");
            Console.WriteLine ();
            Console.WriteLine ("Options:");
            Console.WriteLine ("  --help               This help menu.");
        }
    }
}
```


## See Also


#### Reference
<a href="T_MimeKit_MimeMessage">MimeMessage Class</a><br /><a href="Overload_MimeKit_MimeMessage_Verify">Verify Overload</a><br /><a href="N_MimeKit">MimeKit Namespace</a><br />