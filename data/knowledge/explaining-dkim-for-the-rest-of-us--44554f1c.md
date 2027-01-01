---
title: "Explaining DKIM for the rest of us"
notion_id: 44554f1c-7d23-8170-b459-dc23e0fce564
notion_url: https://app.notion.com/p/Explaining-DKIM-for-the-rest-of-us-44554f1c7d238170b459dc23e0fce564
last_edited: 2026-12-29T05:53:00.000Z
source_url: https://www.lucasfcosta.com/blog/explaining-dkim
tags: ["Article", "Lucas F. Costa Blog", "English", "Email", "Information Security", "Technical Debt", "Security", "Protocols"]
---
For most programmers, DKIM is a ritual involving the publication of a very long DNS record. Like many ceremonies, it is often performed without understanding why it exists or what it does.

Until joining [Resend](https://resend.com/), I knew considerably more about how to troubleshoot DKIM than I knew about DKIM itself. This post is an attempt to spare others that asymmetry.

Here, I'll show how easy it is to pretend to be someone else in email, how DKIM prevents that, and the gaps that DKIM still allows people to exploit.

## Pretending we're Sam Altman

Sending an email is like sending your friend a letter. There's an envelope, which tells mail servers where to deliver it, and there's the letter itself, which includes the headers, the message, and kind remarks (hopefully).

You never see the envelope. When your email client tells you who an email is from, it's reading the `From` header, which is part of the letter.

an email

MAIL FROM:<sam@openai.com>

RCPT TO:<you@example.com>

The envelope tells servers where to deliver it.

The problem is that the protocol servers use to send emails to each other, SMTP, doesn't require anyone to _prove_ that what's in that header is true. In other words, **I can write anything I want in it, and the receiving server will accept it as valid**. Therefore, **anyone can pretend to be anyone else**, at least if we consider only the protocol itself.

So, if I wanted to send you an email as Sam Altman, I wouldn't have to hack anything. I'd just connect to your mail server, like Gmail or Outlook do when they have an email for you, and write his name in the letter.

what an SMTP conversation looks like

say hi

telnet mx.example.com 25220 ready

EHLO localhost250 greets

envelope

MAIL FROM:<sam@openai.com>250 Ok

RCPT TO:<you@example.com>250 Ok

letter

DATA354 Start

From: Sam Altman <sam@openai.com>

To: You <you@example.com>
Subject: quick pulse check
Date: Sun, 8 Nov 2026 12:00:00 +0000

can you indicate directionally good or bad?
satya and others anxious

.

Click any line to see what it does.

At the end of the SMTP conversation above, your mail server said `Ok` without asking for any proof that I'm actually Sam. A few seconds later, you see the email below in your inbox.

your inbox

From: Sam Altman <sam@openai.com>

Subject: quick pulse check

can you indicate directionally good or bad?

satya and others anxious

This is how your email client shows it to you.

Whether Sam Altman actually wrote it is, apparently, none of your mail server's business.

This lack of authentication on SMTP was a reasonable arrangement when email was mostly exchanged between Bob from the computer science department at MIT and Alice from the electrical engineering department at Stanford. It became a considerably less reasonable arrangement once the internet grew from trusted networks of researchers to a global network of strangers who could send messages claiming to be banks, employers, and other people whose identities were worth impersonating.

Naturally, we needed a way to make impersonation harder. One of the solutions was DKIM, which allows domains to digitally sign emails so recipients can verify who signed them and whether their contents have been tampered with.

## How DKIM prevents people from impersonating Sam

The idea behind DKIM is simple. When you send an email, your mail server signs parts of it using a private key and adds that signature to the letter as one more header, just like the `From` and `Subject` headers you've seen above. When the email arrives, the receiving server gets the matching public key from your domain's DNS records and uses it to check the signature.

That public key is what's in the very long DNS record you're asked to add when you set up DKIM.

If the signature matches both the public key and the email that arrived, the server knows that whoever signed the message had access to your domain's private key, and that the signed parts of the message haven't changed, including the `From` header.

None of this is part of SMTP, which still doesn't ask for any proof. It works because emails could already have any headers you want, and SMTP delivers them without caring about what they say. That way, mail servers can add a signature before sending an email and check it when one arrives, without changing the protocol.

The diagram below shows DKIM at work when OpenAI sends you an email. OpenAI's mail server signs it, and yours uses the public key in OpenAI's DNS to check that signature, which fails if someone edits the email along the way.

how DKIM works

**openai.com**mail serverprivate key

**your**mail server

**openai.com DNS**public key

⚷ key

Ahead of time, openai.com publishes its public key in its DNS. The private key never leaves its mail server.

The email I sent you as Sam doesn't have that signature. You can see that in its raw text below, which is what you'd get by clicking "Show original" in Gmail.

your inbox

Received: from localhost by mx.example.com; Sun, 8 Nov 2026 12:00:01 +0000

From: Sam Altman <sam@openai.com>

To: You <you@example.com>

Subject: quick pulse check

Date: Sun, 8 Nov 2026 12:00:00 +0000

can you indicate directionally good or bad?

satya and others anxious

This is what servers actually send each other and usually store. The format is defined in [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322).

As you can see in the raw email above, my message reached your inbox without any authentication. Its `From` header claims that it came from `sam@openai.com`, but there isn't a `DKIM-Signature` header we can use to check whether `openai.com` actually signed this message. All we have is the sender's word for it, and considering how easy it is to pretend to be Sam Altman, that is, directionally, very bad.

If the message had been signed with DKIM, we'd have an additional header containing the information needed to verify its signature.

That header would say which domain signed the message, so we'd query that domain's DNS to retrieve its public key, and then we'd use that key to verify whether the signature was valid. If it was, we'd know that whoever signed the message had access to the matching private key.

The diagram below shows everything that connects a signed email to the real OpenAI, and what goes wrong if you cut any of those links.

why the signature is trusted

click a ✂ to see what goes wrong

**the email**sam@openai.com

**private key**signs emails

**public key**checks signatures

**DNS**openai.com

**OpenAI**the real one

**✓ sent by OpenAI**

Every link holds, so OpenAI must have sent this email.

This only works because the domain that signed the email is the same one that's in the `From` header. I could also sign an email with a domain of my own, like `attacker.example`, and still write `sam@openai.com` in the `From` header. We'll see how to deal with that later on.

Now, let's see how a mail server creates that signature, and how the one receiving the email checks it.

### How a DKIM signature is _actually_ created

A `DKIM-Signature` header is nothing but a long string with multiple key-value pairs separated by semicolons. Each field has a specific meaning, and together they provide the information needed to verify the signature.

Below, you can see what a `DKIM-Signature` header looks like and what each of its fields has.

read the header

DKIM-Signature: ; ; ; ; ; ; ; ;

Pick any field to see what it means.

The fields that matter most come from the three things the sending server does to produce that header:

1. Take a fingerprint of the message's body (`bh=`)
2. Write down which headers it's signing (`h=`), and where to find the public key (`d=` and `s=`)
3. Sign all of that with its private key (`b=`)

The "fingerprint" in the first step is a hash. No matter how long the body is, hashing it gives you a short value of a fixed length, and changing a single character in the body gives you a completely different value. That hash goes in the `bh=` field, which stands for "body hash":

```plain text
DKIM-Signature: bh=26QEaX4fDY2OdaUFBmQRvMYD1SdGUw57OoiIS7mOz1g=;
```

When the message arrives, the recipient hashes the body they got and compares it to `bh=`. If the two are different, someone changed the body along the way.

Of course, whoever changed the body can hash it too. If I intercepted your message, I could write a new body, replace `bh=` with the new hash, and the recipient would see two values that match. The hash only becomes useful once it's signed with a private key I don't have, which is what the last step is for.

Before signing anything, though, the server has to decide what else the signature should cover. If it covered only the body's hash, I could take a message you signed, leave the body exactly as it is, and change the `From` header to `sam@openai.com`. The signature would still be valid because it says nothing about who the message is from.

That's why the server signs headers too. It lists the ones it signed in the `h=` field, so the recipient knows which headers to check.

```plain text
DKIM-Signature: h=from:to:subject:date:message-id;
  bh=26QEaX4fDY2OdaUFBmQRvMYD1SdGUw57OoiIS7mOz1g=;
```

The only header the DKIM specification requires you to sign is `From`, since that's the one telling people who the message is from. If it's not in `h=`, recipients must treat the signature as invalid. The other headers are up to you, but most people also sign at least `To` and `Subject`.

The recipient will also need your public key to check the signature. Sending the key along with the message wouldn't help much, because I could sign a forged message with my own private key and attach my own public key to it. Instead, you publish the key in your domain's DNS records, where I can't change it.

The `DKIM-Signature` header then only has to tell the recipient where to find that key. The `d=` field is the domain that's signing the message, and because a domain can have many keys, there's also a selector, `s=`, which tells the recipient which DNS record has the right one.

The example below shows how the selector and the domain make up the name of the DNS record that has your public key.

publish a key

in the email: the DKIM-Signature header

demo._domainkey.example.com

example.com DNS

wwwA192.0.2.10

demo._domainkeyTXTv=DKIM1; k=rsa; p=**MIIBI…DAQAB**

@MXmx.example.com

Publishing the key in DNS only works because we _assume_ that nobody but the owner of a domain can change its DNS records. DKIM isn't alone in making that assumption. Much of how we establish identity on the internet comes down to who controls a domain's DNS. It's how you can get a TLS certificate for your website, for example, or prove to Google that a domain is yours. If I could edit your DNS records, forged emails would be only one of your problems.

Besides the key's location, the recipient needs to know the DKIM version, which goes in `v=`, and the algorithm used to sign the message, which goes in `a=`. There isn't much to choose here. The only version that exists is `v=1`, even with DKIM2 on the way. Its [spec is still a draft](https://datatracker.ietf.org/doc/draft-ietf-dkim-dkim2-spec/), and it uses a new `DKIM2-Signature` header instead of bumping this field to `v=2`. As for the algorithm, the only one that is widely supported is `a=rsa-sha256`, which means SHA-256 for hashing and RSA for encryption.

```plain text
DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=demo;
  h=from:to:subject:date:message-id;
  bh=26QEaX4fDY2OdaUFBmQRvMYD1SdGUw57OoiIS7mOz1g=;
  b=;
```

Now the only thing missing is `b=`, the signature itself. To get it, the server takes the headers listed in `h=`, adds the unfinished `DKIM-Signature` header you see above, and hashes them all together. Then, it encrypts that single hash with the private key, and the result goes in `b=`.

sign some headers

headers to sign (h=)

the DKIM-Signature header

DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; d=example.com; s=demo; t=1795953600; h=from:to:subject; bh=26QEaX4fDY2OdaUFBmQRvMYD1SdGUw57OoiIS7mOz1g=; b=

Pick which headers to sign. You can change them at any step.

The server hashes all of those headers together, instead of signing them directly, because there's a maximum length to what a private key can sign, and the headers could easily exceed it. The hash always has the same length, no matter how many headers you sign, so it always fits.

Including the `DKIM-Signature` header in that hash is what ties everything together. I can still rewrite the body and update `bh=` to match, or remove `subject` from `h=` so I can change the subject, but either way I've changed something that was signed. The signature no longer matches, and I can't generate a new one without your private key.

change a signed message

the body**good or bad?**

**=**

bh=, its hash**26Q…1g=**

**=**

Everything matches, so the signature is valid.

If you're curious about which other fields exist, you can check the [DKIM specification](https://datatracker.ietf.org/doc/html/rfc6376#section-3.5). For now, the fields we've covered are enough to illustrate how DKIM works.

Once the `DKIM-Signature` header is complete, your mail server puts it at the top of the letter, next to `From` and `Subject`, and sends the letter through the same kind of SMTP conversation you saw earlier.

Now that we have a signed message, let's see how a recipient can verify it.

### How recipients verify DKIM signatures

To verify the signature, the recipient retraces the sender's steps and checks that it ends up with the same values:

1. Fetch the public key from DNS (`d=` and `s=`)
2. Use it to check that the signed headers haven't changed (`h=` and `b=`)
3. Check that the body hasn't changed either (`bh=`)

The signature in `b=` is a hash encrypted with the sender's private key, so the recipient needs the matching public key to decrypt it. To find that key, it puts the selector and the domain together, which gives it the name of the DNS record to query.

In the example below, `example.com` has two keys in its DNS. You can change the selector and the domain to see which key the recipient finds.

find the public key

in the email: the DKIM-Signature header

demo._domainkey.example.com

This is the key that signed the email, so the recipient can go on.

With the key in hand, the recipient decrypts `b=` and gets back the hash that the sender calculated when it signed the message.

That hash tells the recipient what the headers looked like back then, so now it needs to know whether they still look the same. To find out, it does what the sender did. It takes the headers listed in `h=`, adds the `DKIM-Signature` header with an empty `b=`, and hashes them all together.

Now the recipient has two hashes, one from when the message was signed and one from the message it received. If they match, nobody changed those headers along the way. It also means that whoever signed the message had the private key for the domain in `d=`, because otherwise that domain's public key wouldn't have revealed the right hash.

The grids below show both hashes, with one square for each of their 256 bits. If you edit the headers, you'll see what happens to the hash of what arrived.

compare the hashes

decrypt

hash

**=**

what was signedwhat arrived

The hashes are the same, so nobody changed the headers. Now change a letter in one of them.

1 square = 1 bit

So far, though, the recipient has only checked the headers. Someone could have left all of them alone and replaced the body with the story of a prince who has $40 million to share with you, as soon as you cover a small transfer fee.

To catch that, the recipient hashes the body it received and compares the result to `bh=`, the body hash that the sender signed. If someone changed the body, the two won't match, and the signature fails.

The attacker can't get around that by updating `bh=` either. It's part of the `DKIM-Signature` header, which the recipient has just checked, so changing it would have made the previous step fail.

If the body matches too, the recipient knows that the domain in `d=` really signed this message, and that the body and the signed headers still say what they said when it did.

verify the signature

From: Not Sam

To: You

s=demo

d=example.com

bh=, body hash

SHA-256

signed

arrived

This email just arrived, and it says example.com signed it. Did it?

click the subject or the body to change it

There's a catch, though. Changing a single character gives you a completely different hash, and mail servers make small changes to messages all the time, like adding a space or wrapping a long header. Those changes don't affect what the message says, but they'd be enough to break its signature.

To avoid that, both sides convert the message to a standard format before hashing it, which is called "canonicalization". The sender chooses how to do it in the `c=` field, with one value for the headers and another for the body, like the `c=relaxed/relaxed` in our example. With `relaxed`, differences in whitespace are mostly ignored. The alternative is `simple`, which tolerates almost no changes.

## DKIM's limitations and exploits

So far, DKIM has been terrible for my career as a Sam Altman impersonator. If I change an email he signed, the signature breaks, and I can't sign a new one as `openai.com` because I don't have its private key.

For now, the only person who can write Sam Altman's emails is Sam Altman, at least until the AI labs share [their RSA exploit](https://www.tomshardware.com/tech-industry/cyber-security/anthropic-paper-leaves-rsa-encryption-intact-as-global-cybersecurity-panic-intensifies-november-30-study-addresses-theoretical-attacks-on-post-quantum-algorithms) with us mortals. In the meantime, we'll have to improvise.

### Signing with my own domain

I may not have OpenAI's private key, but nothing stops me from having my own. I can buy `attacker.example`, publish a public key in its DNS records, and sign as many messages as I want.

So, let's say I write an email from `Sam Altman <sam@openai.com>` and sign it with my key:

```plain text
DKIM-Signature: v=1; a=rsa-sha256; d=attacker.example; s=demo; h=from:to:subject; ...
From: Sam Altman <sam@openai.com>
```

When your mail server receives it, it looks at `d=`, fetches the public key from `attacker.example`, and checks the signature. Everything matches, because I really did sign that message.

sign with my own domain

I write an email

From: Sam Altman <sam@openai.com>

and sign it with my key, as (pick one)

your mail server got: **my key**

my signature: **made with my key**

I own attacker.example, so its DNS has my key, and my signature is valid. Nobody looked at who's in From.

The trouble is that DKIM only tells your mail server that `attacker.example` signed the message. It never asks what `attacker.example` has to do with the `openai.com` in the `From` header, which is the only part you're going to see.

Somebody has to compare the two, and that's what DMARC is for. DMARC is [a separate standard](https://datatracker.ietf.org/doc/html/rfc9989) that lets a domain publish a rule saying "if a message claims to be from me, I must have signed it." That rule is also a DNS record, so OpenAI could publish one like this:

```plain text
_dmarc.openai.com  TXT  "v=DMARC1; p=reject"
```

Now, when my email arrives, your mail server sees `openai.com` in the `From` header and looks up its DMARC rule. Then, it compares `openai.com` to the `attacker.example` in `d=`, sees that they don't match, and rejects the message, because that's what `p=reject` asks for.

check the DMARC rule

who it says it's fromwho signed it (click to change)

**≠**

the rule in _dmarc.openai.com (pick one)

The domains don't match, so your mail server refuses my email.

Domains can also be more lenient. With `p=quarantine`, they ask for those messages to go to spam, and with `p=none`, they let them through and only ask for reports. Without any rule at all, my email is just another message with a valid signature.

DKIM isn't the only way to pass DMARC, by the way. There's also SPF, which checks whether the server sending the message is allowed to send emails for that domain. Passing either one is enough, but SPF doesn't help me here either, because my server isn't on OpenAI's list.

Recently, [Microsoft started enforcing DMARC](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem/4399730) for anyone sending more than 5,000 emails a day to Outlook.com, Hotmail, and Live.com addresses. Since May 2025, among other requirements, those senders must publish a DMARC rule, even if it's just `p=none`, and the domain that signed the message must match the one in the `From` header. Messages that don't meet those requirements can go to the junk folder or be rejected outright with an error like `550 5.7.515 Access denied, sending domain does not meet the required authentication level`. [Gmail](https://blog.google/products/gmail/gmail-security-authentication-spam-protection/) and [Yahoo](https://senders.yahooinc.com/best-practices/) introduced similar requirements for bulk senders in February 2024.

### Lying about the public key

With DMARC in place, my own domain is no good anymore. The signature has to say `d=openai.com`, so that's what I'll write, even though I'm still signing with my own private key:

```plain text
DKIM-Signature: v=1; a=rsa-sha256; d=openai.com; s=demo; h=from:to:subject; ...
From: Sam Altman <sam@openai.com>
```

Your mail server will ask DNS for the key at `demo._domainkey.openai.com`. If it gets OpenAI's answer, I'm caught, because OpenAI's public key can't decrypt something I signed with mine.

But what if I could answer instead of OpenAI? If your mail server asks for OpenAI's key and I manage to hand it _my_ public key, the signature checks out. The domains match too, so DMARC is happy.

answer the DNS query

I sign an email with my key, but say I'm openai.com

From: sam@openai.com

**d=openai.com**

your mail server asks for openai.com's key (pick who answers)

your mail server got: **OpenAI's key**

my signature: **made with my key**

OpenAI's key doesn't open a signature I made with mine, so I'm caught.

Doing that isn't easy. I'd have to sit on the network between your mail server and its DNS server, or trick that DNS server into remembering a fake answer. Still, it has happened. In 2018, [attackers hijacked traffic meant for Amazon's DNS service](https://www.internetsociety.org/blog/2018/04/amazons-route-53-bgp-hijack/) and used fake answers to send MyEtherWallet users to a copy of the site, where they stole their cryptocurrency.

DKIM can't do anything about that, because it believes whatever DNS says. What helps is [DNSSEC](https://datatracker.ietf.org/doc/html/rfc9364), which does for DNS records what DKIM does for emails. The domain signs its records with a private key, and whoever looks them up can use the matching public key to check that they're real.

Of course, that public key also comes from DNS, so what stops me from faking that one too? The answer is that somebody else vouches for it. The key for `openai.com` is vouched for by `.com`, and the key for `.com` is vouched for by the root of DNS, which sits above every other domain. The root's own key doesn't have to be looked up, because the servers that check DNSSEC already have a copy of it. To fake a single record, I'd have to break that whole chain.

Unfortunately for you, most domains don't use DNSSEC, and plenty of receivers don't check it. For most emails, DKIM is only as trustworthy as the DNS answer your mail server gets.

### Breaking weak keys

If I can't get your mail server to use my key, maybe I can get my hands on OpenAI's.

I already have half of it, since the public key is there in DNS for anyone to see. An RSA public key is essentially a big number made by multiplying two secret prime numbers. If I can find those two primes, I can rebuild the private key and sign anything I want.

How hard that is depends on how long the key is. With a long one, it would take impossibly long. With a short one, it's surprisingly cheap.

In 2011, [a mathematician named Zachary Harris](https://www.wired.com/2012/10/dkim-vulnerability-widespread/) received a recruiting email from Google and noticed that it was signed with a 512-bit key. He paid about $75 for cloud computing to work out Google's private key from its public one, and then used it to send emails that looked like they came from Larry Page to Sergey Brin, and from Brin to Page. The signatures were valid, because they were made with Google's real private key.

Google wasn't alone. Harris found that eBay, Yahoo, Twitter, and Amazon also used 512-bit keys, and that PayPal, LinkedIn, US Bank, and HSBC used 768-bit ones. The original DKIM specification was partly to blame. It asked senders to use at least 1024 bits for keys they'd keep for a long time, but it still told receivers to accept keys as short as 512.

Google switched to 2048-bit keys within days, and [a 2018 update to the standard](https://datatracker.ietf.org/doc/html/rfc8301) told receivers to reject anything shorter than 1024 bits. Today, 2048-bit keys are recommended and common, and working out the private key from one of them isn't practical.

### Sending the same signed message again

So, I can't fake the key and I can't break it. What I can do is get someone who has a key to sign a message for me.

That's easier than it sounds. I create an account at `bigmail.example`, a reputable email provider, and send a single spam message to myself. `bigmail.example` signs it with its own key, as it does with every message its users send.

Now I have a spam message with a perfectly good signature from a domain that people trust. I can't change a single word of it, but I don't need to. I only need to send it to more people.

Remember the envelope and the letter? DKIM signs the letter, but the envelope is where you say who the message should be delivered to, and nothing in DKIM covers it. So I take that same letter, put it in a million envelopes, and send them all from my own servers:

```plain text
MAIL FROM:<bounces@spam.example>
RCPT TO:<victim1@example.com>       <- different for every copy
DATA
DKIM-Signature: v=1; a=rsa-sha256; d=bigmail.example; s=mail; h=from:to:subject; ...
From: Spammer <spammer@bigmail.example>
To: spammer@bigmail.example         <- the same in every copy
Subject: You won!
```

You can swap the envelope yourself below. Each new one goes to someone else, but the letter inside stays the same.

replay an email

DKIM-Signature: d=bigmail.example;

h=from:to:subject; b=mT4xR…9Qk=

From: spammer@bigmail.example

To: spammer@bigmail.example

Subject: You won!

✓ validsignature

RCPT TO:<spammer@bigmail.example>

I sent this letter to myself, so bigmail.example signed it.

Every copy has a valid signature. DMARC doesn't stop them either, because the `From` address really is at `bigmail.example`. To your mail server, this looks like an email from a provider it trusts, so it's far more likely to land in your inbox. This is called a "replay attack".

You may have noticed that the `To` header gives me away, since it has my address instead of yours. Unfortunately, your mail server can't reject a message for that. Emails get delivered to people who aren't in `To` all the time, which is how `Bcc` works.

All that providers can do is make my life harder. They can watch for accounts that send themselves suspicious messages. They can put an expiration date in the signature's `x=` field, but I'll be done within minutes, and receivers don't have to enforce it. They can also switch keys often and delete the old ones from DNS, so that old signatures stop working.

None of that closes the gap, though. As long as the envelope isn't signed, I can keep putting the same letter in new ones.

### Adding headers that weren't signed

Sending spam to a million people is a numbers game, and most of them will ignore me. I'd make a lot more money if I could get a single person to believe they're talking to someone they trust.

Let's say that "Not Sam" is raising money for his startup, and he sends this email to a list of friends that, for some reason, includes me:

```plain text
DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=demo; h=from:to:subject; ...
From: Not Sam <notsam@example.com>
To: Friends <friends@example.com>
Subject: want to invest?
We're opening our round to a few friends. Reply to this email if you want in.
```

I can't change a word of it, but why would I? Not Sam has already written the perfect scam for me. All I need is for the replies to come to me instead of him.

There's a header for that. When an email has a `Reply-To`, your answer goes to that address instead of the one in `From`. Not Sam's email doesn't have one, so I'll add mine and replay the message to you:

```plain text
Reply-To: Not Sam <notsam@attacker.example>
```

Because `Reply-To` isn't in `h=`, adding it doesn't break the signature. As far as you and your mail server can tell, this is a real email from Not Sam, and it mostly is.

So you hit "Reply" and say you're in for $50,000. Not Sam never sees your answer, but I do, and I write back to thank you and send you my bank details. My email comes from `attacker.example`, but you'd have to look closely to notice, because it says "Not Sam" and it's a reply to a conversation that _you_ started. By the time you ask the real Not Sam how the startup is doing, your money is long gone.

Not Sam could have prevented that by listing `reply-to` in `h=`, even though his email doesn't have that header. When you sign a header that isn't there, it gets signed as empty. If I add it later, it's not empty anymore, and the signature breaks.

That doesn't mean I'm done, though. If you're taking too long to reply, I can rush you by adding a second `Subject`:

```plain text
Subject: LAST CHANCE: round closes today      <- added by me, shown by some clients
From: Not Sam <notsam@example.com>
To: Friends <friends@example.com>
Subject: want to invest?                      <- signed, and checked by your mail server
```

Emails aren't supposed to have two subjects, but plenty of software accepts them anyway. When there are two, DKIM checks the one closest to the bottom, while some mail clients show the one closest to the top. Your mail server sees that the original subject is intact and lets the email through, while you read whatever I wrote, with Not Sam's name next to it.

The solution is the same as before. Not Sam can list each important header one more time than it appears in the email, like `h=from:from:subject:subject`. The second `subject` gets signed as empty, so adding one breaks the signature. This is called "oversigning".

### Hiding behind broken signatures

Everything I've tried so far was about ending up with a valid signature. But what happens if I just send you a message with a broken one?

You'd expect your mail server to reject it. The problem is that plenty of honest emails have broken signatures too. Mailing lists add `[team]` to the subject and a footer with an unsubscribe link. Forwarding services and security tools rewrite links or add warnings. All of them change the message after it was signed.

Email providers learned how common this is the hard way. In 2014, [Yahoo and then AOL](https://tidbits.com/2014/06/17/yahoo-and-aol-damage-mailing-lists-and-email-forwarding/) started using DMARC's `p=reject` to have receivers reject any message claiming to be from their domains that wasn't properly signed by them. Their users' messages to mailing lists started bouncing almost immediately, because the lists had modified them along the way. That's why many mailing lists now replace the sender with something like "Sam via team-list" instead of passing the original along.

So, unless a domain has a strict DMARC rule, receivers treat a broken signature about the same as no signature at all. That's good enough for me. I can copy a signature from a real email, paste it into a forged one, and all your mail server will see is this:

```plain text
Authentication-Results: mx.example.com; dkim=fail header.d=example.com
```

A real message that went through a mailing list would look exactly the same. Because your mail server can't tell them apart by their signatures, it has to fall back on weaker signals, like the sender's reputation and the content of the message.

An extension called ARC (Authenticated Received Chain) tries to fix this by letting each service that changes a message add a signed note saying "the original signature was valid when I received it". That only helps if your mail server trusts the service writing the note, though. After all, I could write one too.

DKIM2 is being designed to close this gap and the one that lets me replay messages, but that's a subject for another post.

## Putting it all together

Email doesn't have any authentication. Anyone can write whatever they want in the `From` header, and the protocol will happily deliver it.

By the time that became a problem, everybody was already using email, so authentication had to be added on top of it. DKIM does that with two things that already existed, which are email headers and DNS.

When you send an email, your mail server signs it, including the `From` header, with a private key that only your domain has. The signature goes in a new header, and the public key goes in your domain's DNS, where only you can put it.

Whoever receives the email gets that public key and uses it to check the signature. If it matches, the email was signed by the domain the key came from, and nobody has changed what was signed.

Then, there's only one thing left to check, which is whether that domain is the same one that's in the `From` header, and that's what DMARC is for. If it is, the email really came from the domain it says it came from.

All of that depends on mail servers being able to find your public key, which is what's inside that very long DNS record everybody asks you to publish.

And now you know what that record is for.
