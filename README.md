<p align="center">
  <img src="readme-images/ward-banner-slim.png" width="800" alt="Ward. Perfect secrecy, in your pocket. Version 0.1, Android 12 or newer, no servers, no accounts, Tor built in.">
</p>

Ward is a one-time pad (OTP) messenger for Android. It seals your messages with the only cipher mathematically proven unbreakable, even by a quantum computer, when the pad is truly random and never reused (Shannon, 1949). The pad is made on your phone from its own timing noise, tested, and handed over in person by touch. Ward also sends ordinary texts to anyone, like your phone's own messaging app, and labels every message PLAIN, STRONG, STRONG+ or PERFECT so you always know what protects it. No servers. No accounts.

<table>
<tr><td><b>Version</b></td><td>0.1</td></tr>
<tr><td><b>Runs on</b></td><td>Android 12 or newer, 64-bit ARM phones only</td></tr>
<tr><td><b>Servers</b></td><td>none</td></tr>
<tr><td><b>Accounts</b></td><td>none</td></tr>
<tr><td><b>Network</b></td><td>Tor built in; your own relay if you want one</td></tr>
<tr><td><b>Licence</b></td><td>AGPL-3.0-only, or a paid commercial licence from AriaLabs Systems LLC</td></tr>
<tr><td><b>Get it</b></td><td><a href="../../releases/tag/v0.1"><b>Release v0.1</b></a>: the signed app, the source it was built from, and its test vectors</td></tr>
<tr><td><b>The book</b></td><td>Consumer Theoretics, Volume 1: the whole of Ward explained, and its full source printed (<a href="#volume-1-the-book-and-how-to-use-it">how to use it</a>)</td></tr>
</table>

## Why Ward exists

Almost every private message sent today is protected by hard maths: problems believed to be too slow to solve. Believed, not proven. On the day that maths falls, to a quantum computer or to a new idea, every message recorded before that day can be opened.

A one-time pad does not lean on hard maths at all. Shannon proved in 1949 that a message sealed with a truly random pad, used once and kept secret, gives away nothing about what it says, however much computing power is brought against it. The pad has always worked. What was missing was a way for ordinary people to make one and hand it over.

Ward is the first stone of **Consumer Theoretics**, the AriaLabs Systems research programme for putting that kind of proven secrecy on the devices people already own. Ward does it on an ordinary Android phone: the pad is made on the phone, tested, and handed over in person.

- The foundational paper: [Consumer Theoretics: Information-Theoretic Security on the Phone You Already Own](https://doi.org/10.5281/zenodo.24638336).
- What breaks when the maths falls, what still stands, and how to get ready: [Before the Fall](https://doi.org/10.5281/zenodo.24638354).

We are laying the foundations, not finishing the building. Ward 0.1 is a first public release. The method, the tests and the full source are here so that anyone can check them, attack them and build on them. We hope others will find where it breaks, and take up the fight to give the world perfect secrecy before the fall.

## Getting started

1. Download the app from [Release v0.1](../../releases/tag/v0.1) and check its fingerprint (next section) before you install it.
2. Open Ward and set your lock.
3. To link with someone: in Contacts, add them and pick **How are you meeting them?** In person gives PERFECT (phones back to back, or an SD card); not met yet gives STRONG, with invite words.
4. Read the eight check words out loud to each other. If they match, nobody is in the middle.
5. Text as you always do. Every message shows its label, so you always know what protects it.

## Verify before you install

The three files on the release, and their SHA-256 fingerprints:

```
f0820994032dbf2c1a24aae5bb6ff47db57398589c46111a73cb163099e41cb6  ward-0.1-release-signed.apk
9fab2369fbfed2f3df710ab89d6f0704fb5ffdb52fb443fcc1ba29af7a12d78c  ward-0.1-source.zip
2a3a9e4d133a9cacd6ad9ce3ade1a029196aaef6fd5a87936176631affbab84b  ward-0.1-seal-vectors.zip
```

Save those three lines as `SUMS.txt` next to the files and run `shasum -a 256 -c SUMS.txt` (on Linux: `sha256sum -c SUMS.txt`). Every line must say OK. The app is 5,875,932 bytes, the source 60,711,705 bytes, the vectors 629,394 bytes.

The key that signs Ward. After you install, Ward shows the same number under Settings > About Ward, and Android refuses any update signed with a different key:

```
65b47e2efbde244220a2d86907dcc8a3e2bc02bc3e095e0698aa3b3039f0fbe4
```

The "Source code" archives GitHub adds to every release hold only this README; the real source is `ward-0.1-source.zip`.

## Check it yourself in ten minutes

For anyone who would rather test Ward than trust it. Every PERFECT message goes through one small seal: pad bytes used once to hide the words, then a one-time tag. `ward-0.1-seal-vectors.zip` lets you check it byte by byte.

1. **The seal, 187 cases.** 25 that must seal exactly, 158 that must be refused, 4 that must not seal, made from the specification text and not from Ward's code.
   ```
   unzip ward-0.1-seal-vectors.zip
   cd ward-0.1-seal-vectors/ROSETTA-CARD
   python3 -B seal-card.py ../SEAL-VECTORS/vectors-2026-11-04.txt
   ```
   Must print `187 of 187 cases pass`.
2. **Ward's own seal and pad store.** Unzip `ward-0.1-source.zip`, set `WARD` to its `ward-0.1` folder, and follow steps 4 and 5 of the vectors archive's README.md. Ward's signed `PadSeal.java` must print `JAVA SCORE 187 of 187`; its `PadStore.java` must print `JAVA PadStore: 138 of 138 events match the vectors`.
3. **Ward's own tests.** In the source folder: `chmod +x tools/referee/ea_non_iid`, then `bash tools/referee/all.sh`. Every test program runs on the shipped code, then again against deliberately broken copies of it, and a test that cannot fail on a broken copy counts as a failure. Needs a Mac with Apple silicon, a JDK 17 or newer, Python 3, and Node.js with OpenSSL 3.5 or newer.

The seal's specification: [doi:10.5281/zenodo.24638344](https://doi.org/10.5281/zenodo.24638344). Volume 1, Book A, "Start here" walks through the same checks by hand.

## What backs every claim

- **65 referees, 521 planted breaks.** Every test runs on the shipped code, then on deliberately broken copies of it; a test that cannot catch a break counts as a failure. Volume 1, Book A lists every one.
- **Checked against tools we did not write.** X25519, HKDF, SHA-3 and ML-KEM-1024 against OpenSSL, both ways; the RFC 7748, RFC 9106 and RFC 7693 test vectors, and BIP-340's official vectors. The pad's noise test gives the same numbers as NIST's own SP 800-90B tool.
- **Two seals, written apart, must agree byte for byte.** That is the 187-case check above.
- **The book rebuilds the program.** Two PDF readers we did not write (poppler and Apple's PDFKit) rebuilt all 304 files printed in Book B byte for byte from its pages and matched all 463 page fingerprints; a copy with one character changed failed on both.
- **One signing key.** Android refuses any update signed with a different key, and Ward shows the fingerprint it read from your installed copy.

## The four labels

| Label | What protects the message |
|---|---|
| <img src="readme-images/tag-perfect.png" height="22" alt="PERFECT"> | A one-time pad made on your phone from its own timing noise, tested with NIST's methods, and handed over in person. Every pad byte is used once. A PERFECT text also has STRONG locked on top of the pad. |
| <img src="readme-images/tag-strong-plus.png" height="22" alt="STRONG+"> | A far-away top-up: a pad computed from two small secrets sent hidden under your in-person pad. Above STRONG, below PERFECT. |
| <img src="readme-images/tag-strong.png" height="22" alt="STRONG"> | X25519 and ML-KEM-1024 together: both would have to be broken. Used before you have met. |
| <img src="readme-images/tag-plain.png" height="22" alt="PLAIN"> | An ordinary text or picture message. Your carrier can read and keep it; Ward protects it on your phone only. |

## What Ward protects

- Ward messages between linked phones: sealed (STRONG or PERFECT) and sent only through Tor.
- Everything Ward keeps on the phone: sealed under your lock and the phone's security chip.
- Who sent a sealed message, to whom, and what it says: relays never see them.
- What you type: Ward has its own keyboard, so no keyboard app sees it.
- Wrong tries never erase anything.

Ward lists everything it cannot hide, in plain words, inside the app (Settings > About Ward > **What Ward cannot hide**) and in HONESTY.md in the source archive.

One known problem in 0.1: someone you have linked with may be able to make Ward close by sending a specially made message. We know of no way it exposes your messages or keys. Until it is fixed, link only with people you trust.

## How it works

1. Your phone makes the pad from its own timing noise and tests it with NIST's methods before it is ever used.
2. You hand it over in person: phones back to back (up to 49 MB), or on an SD card (up to 16 GB, made ahead in pieces).
3. You check eight words out loud. If they match, nobody is in the middle.
4. Every message uses a piece of the pad, once: texts, pictures, files, voice notes and 15-second video clips, labelled PERFECT.
5. Pictures, files, voice notes and clips burn as they open; burn any message and Ward shows the proof from the phone's security chip.
6. It travels over Tor, built in. There are no servers of ours for a message to pass through.
7. Not met yet? Link with invite words, at STRONG. Pad running low? Make a new one when you meet, or top up from far away, at STRONG+.

<p align="center">
  <img src="readme-images/ward-sealed-chat.png" width="150" alt="A PERFECT chat: your message open, theirs sealed with Crack">
  <img src="readme-images/ward-plain-chat.png" width="150" alt="A PLAIN chat: an ordinary text your carrier can read">
  <img src="readme-images/ward-S65-honest-list-top.png" width="150" alt="What Ward cannot hide: the top of the honest list">
</p>

> [!NOTE]
> **Adding a Ward user who has no phone number.** In Ward 0.1: Contacts > **+ Add contact**, name it "Placeholder", type any made-up number, **Save** > **How are you meeting them?** > pick how you're linking > at **Linked - who is this?** Ward fills in "Placeholder": replace it with their name > **Save as a Ward user**. Then delete the placeholder contact; the link stays. Don't use **Invite to Ward** on the placeholder: that sends a real text to the made-up number. A Ward user with no number is reached over the internet, so turn on **Settings > Ward to Ward > Internet link**. Version 0.1.1 adds a button for this.

## Volume 1: the book, and how to use it

**Foundations for Theoretically Perfect Communication in the Quantum Age.** *Consumer Theoretics, Volume 1: Perfect Secrecy on the Phone You Already Own.* Free to read, share and translate (CC BY-NC 4.0). [Read or download Volume 1 on Zenodo](https://doi.org/10.5281/zenodo.25852316)

It is two books, and each has its own job:

- **To understand Ward: Book A, The Commentary (112 pages).** Why each part of Ward is there, in plain words: how the pad is made from the phone's timing noise, how a message is sealed, how pads cross between phones, what travels over the network, what the screens promise, and how each claim was checked.
- **To test Ward instead of trusting it: Book A, "Start here: check it yourself" (pages 9 to 23).** The seal checked byte by byte, with answers to check against and a program short enough to read in five minutes. It uses the same `ward-0.1-seal-vectors.zip` as the checks above.
- **To check the code itself: Book B, The Source (468 pages).** Ward 0.1 printed as signed, with a fingerprint on every sheet, so anyone can rebuild every printed file from the pages and compare it with the signed program.

## Read more

- **The doctrine behind PERFECT.** [AriaVenona](https://doi.org/10.5281/zenodo.20499273) and [Perfect Is Not Enough: Sixteen Laws for One-Time-Pad Systems](https://doi.org/10.5281/zenodo.23992981).
- **Credit.** The one-time pad is Vernam's cipher (1917) and Shannon proved its perfect secrecy (1949). Our contribution is the work built on it: making the pad on an ordinary phone, handing it over by touch, and the implementations and tests that let anyone check the claim.

## Licence

AGPL-3.0-only, or a paid commercial licence from AriaLabs Systems LLC. LICENSE, COMMERCIAL-LICENSE.md and NOTICE (the parts made by others, under their own licences) are in this repository and inside `ward-0.1-source.zip`. Copyright 2026 AriaLabs Systems LLC. Bug reports and ideas are welcome.

## Report a problem

Privately: the **Security** tab > **Report a vulnerability**, or [open a private report here](../../security/advisories/new). Please never report a security problem in a public issue: that tells everyone before there is a fix.

What to put in a report: the Ward version (Settings > About Ward) or the fingerprint of the file you downloaded; your phone's make, model and Android version; what you did, what you expected, and what happened. Use a throwaway Ward with made-up names and 555 numbers: never send your six words or PIN, a backup code, a pad, or a real message.

<p align="center"><sub>AriaLabs Systems LLC · <a href="https://arialabssystems.com">arialabssystems.com</a></sub></p>
