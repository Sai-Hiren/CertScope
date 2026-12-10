<img src="banner.svg" alt="CertScope — a certificate, in plain English" width="900">

# CertScope

Paste a certificate. Read what it says.

No server, or upload, or build step. One HTML file that runs in the tab.

**[Try it now and here→](https://sai-hiren.github.io/CertScope/)**

---

## What this is

`openssl x509 -text` tells you everything. That's the problem.

It prints about two hundred lines of ASN.1, and if you already know what you're
looking for it's the right tool. But most of the time the actual question is
smaller than that. Is this thing expired. Why won't Chrome load the page. What
names does it cover. Which of these two hundred lines is the one that matters.

So this answers the small questions and stops. What the certificate is for, who
signed it, what it covers, when it dies, and whether anything about it is wrong.

It's a reading tool. It doesn't scan anything, doesn't connect to anything, and
doesn't check signatures.

---
<!-- Sometimes writing readme is so fun. -->
## What and why Certificates, briefly

A TLS certificate is how a server proves it's the site you typed in. The
encryption is a separate problem. The certificate is the identity half.

It's a small signed document which tells who it's for, who signed it, a public key, a
validity window, a list of hostnames, and a signature over all of that. Your
browser trusts a few hundred root CAs. If the certificate chains back to one of
them and nothing has expired, you get the padlock.

These things break constantly and expire and they get issued for the wrong name.
Somebody reuses a 1024-bit key from 2012. A load balancer serves them in the wrong
order. From the user's side every one of those looks identical which would be connection
refused.

The bytes are DER, which is binary ASN.1. Since binary doesn't copy-paste, it gets
wrapped in base64 between two marker lines. That wrapper is PEM. It's what comes
out of `openssl`, out of an nginx `ssl_certificate`, out of a `.pem` or `.crt`
file. This reads PEM.

---

## How to Use it

Paste a PEM into the box and press Explain it. Or drag a file onto the box and
it reads it locally and runs straight away.

If you don't have one handy **Try a sample** loads the BadSSL client certificate. It's a
real certificate, issued by a CA, which
makes it a good demonstration.

You get a verdict in a sentence, then the fields, then a note if there's anything
worth knowing.

---

<!-- I hope someone is reading this, meow meow -->
## What it flags

Expired. Not valid yet. Expiring inside thirty days. RSA under 2048 bits. SHA-1
signatures. No SANs. Self-signed.

It also works out whether it's looking at a server certificate, a client
certificate, or a CA certificate, because the expectations differ. A client
certificate identifies a person or a device, not a hostname, so having no SANs is
correct. Warning about it there would just be wrong.

The SAN check deserves a note. Browsers ignore the Common Name now and read only
the Subject Alternative Names. A certificate with a perfect-looking CN and no SANs
fails in every current browser, and it surprises people precisely because the
certificate looks fine at a glance.

---

## What it won't do

It doesn't verify the signature. It reads what the certificate claims and reports
it. A forged certificate with convincing fields would parse perfectly. It
explains, it doesn't vouch.

It doesn't look at the chain above the leaf, doesn't check revocation, and never
contacts your server. If you paste a chain it reads the first certificate and
ignores the rest.

And it doesn't know your policy. Thirty days is a convention, not a rule. Plenty
of people would want ninety.

---
<!-- I am stuck, what to write moreeee? -->

## Getting one to test with

From a live site:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null \
  | openssl x509 -outform PEM > example.pem
```

Or make your own:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 90 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=demo.local" \
  -addext "subjectAltName=DNS:demo.local,DNS:www.demo.local,IP:127.0.0.1"
```

That comes back as fine, 2048-bit, three SANs, ninety days.

To see the failure paths, generate something weak:

```bash
openssl req -x509 -newkey rsa:1024 -nodes -days 90 \
  -keyout weak.key -out weak.pem -subj "/CN=weak.local"
```

That one gets "A real problem". A genuinely expired certificate is harder, because
days 1 counts forward from now rather than putting the date in the past. You
need to backdate it, and faketime is the easy way:

```bash
faketime '2 years ago' openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout old.key -out old.pem -subj "/CN=old.local"
```

---

## Running it

```bash
git clone https://github.com/Sai-Hiren/CertScope.git
```

Then double-click index.html. It works from file://, there's nothing to
install, and no server to start.



---
<!-- Fahhh done -->

## License

MIT.

Built by **Sai Hiren**.
