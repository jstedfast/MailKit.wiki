# Working with S/MIME

This topic contains the following sections:
&nbsp;<ul><li><a href="#creating-your-own-s/mime-context">Creating your own S/MIME Context</a></li>&nbsp;
<li><a href="#encrypting-messages-with-s/mime">Encrypting Messages with S/MIME</a></li>&nbsp;
<li><a href="#decrypting-s/mime-messages">Decrypting S/MIME Messages</a></li>&nbsp;
<li><a href="#digitally-signing-messages-using-s/mime">Digitally Signing Messages using S/MIME</a></li>&nbsp;
<li><a href="#verifying-s/mime-digital-signatures">Verifying S/MIME Digital Signatures</a></li>&nbsp;
<li><a href="#see-also">See Also</a></li></ul>

## Creating your own S/MIME Context

Before you can begin using MimeKit's S/MIME support, you will need to decide which database to use for certificate storage.


If you are targetting any of the **Xamarin** platforms (or Linux), you won't need to do anything (although you certainly can if you want to) because, by default, MimeKit will automatically use the **Mono.Data.Sqlite** binding to <a href="https://www.sqlite.org/">SQLite</a>.


If you are, however, on any of the **Windows** platforms, you'll need to pick a <a href="http://msdn2.microsoft.com/en-us/library/ax3wd0k9" target="_blank">System.Data</a> provider such as <a href="https://www.nuget.org/packages/System.Data.SQLite">System.Data.SQLite</a>. Once you've made your choice and installed it (via NuGet or however), you'll need to implement your own <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> subclass. Luckily, it's very simple to do. Assuming you've chosen **System.Data.SQLite**, here's how you'd implement your own <a href="T_MimeKit_Cryptography_SecureMimeContext">SecureMimeContext</a> class:


**C#**<br />
``` C#
public class MySecureMimeContext : DefaultSecureMimeContext
{
    public MySecureMimeContext ()
        : base (OpenDatabase ("C:\\wherever\\certdb.sqlite"))
    {
    }

    static IX509CertificateDatabase OpenDatabase (string fileName)
    {
        var builder = new SQLiteConnectionStringBuilder ();
        builder.DateTimeFormat = SQLiteDateFormats.Ticks;
        builder.DataSource = fileName;

        if (!File.Exists (fileName))
            SQLiteConnection.CreateFile (fileName);

        var sqlite = new SQLiteConnection (builder.ConnectionString);
        sqlite.Open ();

        return new SqliteCertificateDatabase (sqlite, "password");
    }
}
```

To register your class, you can use the following code snippet:


**C#**<br />
``` C#
// Note: by registering our custom context it becomes the default S/MIME context
// instantiated by MimeKit when methods such as Encrypt(), Decrypt(), Sign(), and
// Verify() are used without an expliit context.
CryptographyContext.Register (typeof (MySecureMimeContext));
```

Now you are ready to encrypt, decrypt, sign and verify messages using S/MIME!



## Encrypting Messages with S/MIME

Instead of using a _multipart/encrypted_ MIME part to encapsulate encrypted content like OpenPGP, S/MIME uses _application/pkcs7-mime_. To encrypt any <a href="T_MimeKit_MimeEntity">MimeEntity</a>, simply use the <a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_Encrypt">ApplicationPkcs7Mime.Encrypt</a> method:


**C#**<br />
``` C#
public void Encrypt (MimeMessage message)
{
    // encrypt our message body using our custom S/MIME cryptography context
    using (var ctx = new MySecureMimeContext ()) {
        // Note: this assumes that each of the recipients has an S/MIME certificate
        // with an X.509 Subject Email identifier that matches their email address.
        //
        // If this is not the case, you can use SecureMailboxAddresses instead of
        // normal MailboxAddresses which would allow you to specify the fingerprint
        // of their certificates. You could also choose to use one of the Encrypt()
        // overloads that take a list of CmsRecipients, instead.
        message.Body = ApplicationPkcs7Mime.Encrypt (ctx, message.To.Mailboxes, message.Body);
    }
}
```
&nbsp;<table><tr><th>![Tip](media/AlertNote.png) Tip</th></tr><tr><td>
When you know that you will be encrypting a message, it may be a good idea to use a <a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a> instead of a <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> for each of the recipients, allowing you to specify the unique fingerprint of each recipient's X.509 certificate.</td></tr></table>

## Decrypting S/MIME Messages

As mentioned earlier, S/MIME uses an _application/pkcs7-mime_ part with an _smime-type_ parameter with a value of _enveloped-data_ to encapsulate the encrypted content.


The first thing you must do is find the <a href="T_MimeKit_Cryptography_ApplicationPkcs7Mime">ApplicationPkcs7Mime</a> part (see the section on <a href="WorkingWithMessages#TraversingMessages">Working with Messages</a>).


**C#**<br />
``` C#
public MimeEntity Decrypt (MimeMessage message)
{
    var pkcs7 = message.Body as ApplicationPkcs7Mime;

    if (pkcs7 != null && pkcs7.SecureMimeType == SecureMimeType.EnvelopedData) {
        // the top-level MIME part of the message is encrypted using S/MIME
        return pkcs7.Decrypt ();
    } else {
        // the top-level MIME part is not encrypted
        return message.Body;
    }
}
```


## Digitally Signing Messages using S/MIME

S/MIME can use either a _multipart/signed_ MIME part or a _application/pkcs7-mime_ MIME part for signed data.


To digitally sign a <a href="T_MimeKit_MimeEntity">MimeEntity</a> using a _multipart/signed_ MIME part, it works exactly the same as it does for <a href="WorkingWithPGP#Sign">OpenPGP</a> using <a href="Overload_MimeKit_Cryptography_MultipartSigned_Create">MultipartSigned.Create</a>


**C#**<br />
``` C#
public void MultipartSign (MimeMessage message)
{
    // digitally sign our message body using our custom S/MIME cryptography context
    using (var ctx = new MySecureMimeContext ()) {
        // Note: this assumes that the Sender address has an S/MIME signing certificate
        // and private key with an X.509 Subject Email identifier that matches the
        // sender's email address.
        var sender = message.From.Mailboxes.FirstOrDefault ();

        message.Body = MultipartSigned.Create (ctx, sender, DigestAlgorithm.Sha1, message.Body);
    }
}
```

You can also do your own certificate lookups instead of relying on email addresses to match up with the user's certificate.


**C#**<br />
``` C#
public void MultipartSign (MimeMessage message, X509Certificate2 certificate)
{
    // digitally sign our message body using our custom S/MIME cryptography context
    using (var ctx = new MySecureMimeContext ()) {
        var signer = new CmsSigner (certificate) {
            DigestAlgorithm = DigestAlgorithm.Sha1
        };

        message.Body = MultipartSigned.Create (ctx, signer, message.Body);
    }
}
```

You can also choose to digitially sign a <a href="T_MimeKit_MimeEntity">MimeEntity</a> using the _application/pkcs7-mime_ format using <a href="Overload_MimeKit_Cryptography_ApplicationPkcs7Mime_Sign">ApplicationPkcs7Mime.Sign</a>


**C#**<br />
``` C#
public void Pkcs7Sign (MimeMessage message)
{
    // digitally sign our message body using our custom S/MIME cryptography context
    using (var ctx = new MySecureMimeContext ()) {
        // Note: this assumes that the Sender address has an S/MIME signing certificate
        // and private key with an X.509 Subject Email identifier that matches the
        // sender's email address.
        var sender = message.From.Mailboxes.FirstOrDefault ();

        message.Body = ApplicationPkcs7Mime.Sign (ctx, sender, DigestAlgorithm.Sha1, message.Body);
    }
}
```
&nbsp;<table><tr><th>![Tip](media/AlertNote.png) Tip</th></tr><tr><td>
When you know that you will be signing a message, it may be a good idea to use a <a href="T_MimeKit_Cryptography_SecureMailboxAddress">SecureMailboxAddress</a> instead of a <a href="T_MimeKit_MailboxAddress">MailboxAddress</a> for the sender, allowing you to specify the unique fingerprint of the sender's X.509 certificate.</td></tr></table>

## Verifying S/MIME Digital Signatures

As mentioned earlier, S/MIME typically uses a _multipart/signed_ part to contain the signed content and the detached signature data.


A _multipart/signed_ contains exactly 2 parts: the first <a href="T_MimeKit_MimeEntity">MimeEntity</a> is the signed content while the second <a href="T_MimeKit_MimeEntity">MimeEntity</a> is the detached signature and, by default, will be an <a href="T_MimeKit_Cryptography_ApplicationPkcs7Signature">ApplicationPkcs7Signature</a> part.


Because the _multipart/signed_ part may have been signed by multiple signers, it is important to verify each of the digital signatures (one for each signer) that are returned by the <a href="Overload_MimeKit_Cryptography_MultipartSigned_Verify">Verify</a> method:


**C#**<br />
``` C#
public void VerifyMultipartSigned (MimeMessage message)
{
    if (message.Body is MultipartSigned) {
        var signed = (MultipartSigned) message.Body;

        foreach (var signature in signed.Verify ()) {
            try {
                bool valid = signature.Verify ();

                // If valid is true, then it signifies that the signed content
                // has not been modified since this particular signer signed the
                // content.
                //
                // However, if it is false, then it indicates that the signed
                // content has been modified.
            } catch (DigitalSignatureVerifyException) {
                // There was an error verifying the signature.
            }
        }
    }
}
```

It should be noted, however, that while most S/MIME clients will use the preferred _multipart/signed_ approach, it is possible that you may encounter an _application/pkcs7-mime_ part with an _smime-type_ parameter set to _signed-data_. Luckily, MimeKit can handle this format as well:


**C#**<br />
``` C#
public void VerifyPkcs7 (MimeMessage message)
{
    var pkcs7 = message.Body as ApplicationPkcs7Mime;

    if (pkcs7 != null && pkcs7.SecureMimeType == SecureMimeType.SignedData) {
        // extract the original content and get a list of signatures
        MimeEntity original;

        // Note: if you are rendering the message, you'll want to render the
        // original mime part rather than the application/pkcs7-mime part.
        foreach (var signature in pkcs7.Verify (out original)) {
            try {
                bool valid = signature.Verify ();

                // If valid is true, then it signifies that the signed content
                // has not been modified since this particular signer signed the
                // content.
                //
                // However, if it is false, then it indicates that the signed
                // content has been modified.
            } catch (DigitalSignatureVerifyException) {
                // There was an error verifying the signature.
            }
        }
    }
}
```


## See Also


#### Other Resources
<a href="WorkingWithMessages">Working with Messages</a><br />