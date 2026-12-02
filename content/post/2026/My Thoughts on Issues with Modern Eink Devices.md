---
title: My Thoughts on Issues with Modern Eink Devices
author: SNTagore
tags:
  - tech
  - eink
  - journalling
  - kobo
  - remarkable-tablet
  - ebook
added date: 2026-08-25, 5:53:50 pm
modified date: 2026-12-02, 3:55:37 pm
date: 2026-12-02T00:00:00
layout: post
summary: |-
  As a long-time user of e-ink devices, I've found there are a number of issues with the current ecosystem. I've been fighting with them for a long time, waiting for the technology and design to catch up to where it should be.

  Here, I briefly look at the current state of the digital emarket with a very personal flavor.
---

As a long-time user of e-ink devices, I've found there are a number of issues with the current ecosystem. I've been fighting with them for a long time, waiting for the technology and design to catch up to where it should be.

Many of the issues I see are rooted in software, or in an effort to monetize subscriptions. Across companies, subscriptions focus on features that should arguably be enabled by default. Instead, companies should turn toward offering connectivity and positioning themselves as a platform. What I mean is this: instead of charging customers for minor features piecemeal, there's more future in charging enterprise-level customers for access to the system. Libro.fm, for example, has announced an audiobook/ebook companion system. If Kobo played its cards right, it could have become the de facto retailer powering ebook sales for companies like Libro.fm.

![[Blog/static/images/posts/boy-reading-adventure-story-1923-norman-rockwell-1537649857.jpg|Boy Reading Adventure Story, Norman Rockwell (1923)]]

The ebook space is something I'm still reading into, but my overall understanding is that a major force holding back digital reading is the fear of piracy. It's ironic, then, that the resulting friction and difficulty of using these locked-down digital systems has pushed me _toward_ physical books rather than away from them.

I just don't see the progress that should be happening. From production challenges to feature mismatches, there are a number of issues at play. I'll disclose upfront that I've been a heavy Kobo user and also use a reMarkable tablet. There are e-readers out there running Android, but they lack the design restraint and industry-standard formatting I'd need to switch. I'll also admit I'm ardently against the Amazon ecosystem: technologically ambitious, perhaps, but a closed system that's self-limiting and not worth investing in.

## Scope Creep

Due to market pressures and slow development, e-ink devices still aren't where they should be more than 15 years after the first commercial release. Like most tech products, the focus has turned to gimmicky, general-purpose features, at the expense of what these devices should actually do well.

My issues with modern e-ink come down to three things:

- **Inability to have thumbed-through books**
- **Poor implementation of color screens and limited product options**
- **Closed ecosystems** (particularly Kobo's)

## Inability to Have Thumbed-Through Books

One feature I've long wanted is the ability for a book to grow old _with_ me. I subscribe to the idea that some books need underlining, accumulated notes and questions, marginalia, and dog-eared pages. One of the most satisfying outcomes of reading a book is returning to it later and realizing how much you've grown since.

It could be argued that e-readers with pen compatibility already meet this need. But they fail to preserve notes over the long term. If a book is deleted from the device, or the device crashes, there's currently no way to recover handwritten notes. In practice, any notes you make will likely only last until you finish the book.

When e-ink devices can reliably preserve handwritten notes, and they're far from that today, e-ink can become a true digital book. Until then, it's an emulator.

## Poor Implementation of Color Screens and Limited Product Options

Color screen rollout across major e-reader makers is a bit controversial. Everyone agrees color is the right direction, but removing black-and-white options at the same time removes any real choice. Most people agree black-and-white displays had sharper resolution and deeper blacks than current color displays, and I suspect the real bottleneck is [E Ink's effective monopoly](https://blog.the-ebook-reader.com/2026/07/30/the-e-ink-monopoly-over-ereaders-and-enotes-needs-to-end-video/) on the underlying panel technology.

There's little use in pointing fingers at individual companies here. It's simply a fact that producing e-ink screens is difficult right now, and even Amazon is constrained by E Ink's position as the sole panel supplier.

## Closed Ecosystems and Lack of Access to Our Personal Libraries

The recent release of Kobo Stacks, alongside the availability of Libby, Readwise, and other services meant to enable a true digital personal library, should mean we finally have a way to access our files from anywhere. In practice, though, most of the features you'd expect from a personal library still aren't there.

**Kobo**

- If you own multiple Kobo devices, reading-progress sync across them is poorly implemented.
- Dropbox access is blocked unless you jailbreak the device. For a while I used Syncthing, with great difficulty, just to sync files across two Kobo devices.
- There's no way to send files to a Kobo without Kobo Stacks, regardless of whether the device can connect over local Wi-Fi or Bluetooth.
- It's difficult to add books from sources outside Kobo's own store, or to get a proper integration with software like Readwise. (Readwise may now compete with Stacks, but I see little use in Stacks, since it doesn't integrate the articles I read frequently.)

**reMarkable**

- A similarly closed ecosystem to Kobo's. Limited access to software like Readwise, which should be a natural pairing.
- Inability to parse digital books or large PDFs in a way that makes sense.

This problem is complicated, and solving it would require significant investment and likely discontinuing support for older e-readers. The underlying architecture needs a real overhaul. I mentioned earlier that piracy fears play a role here; while efforts to manage digital rights, from Adobe Digital Editions to newer systems like BookFusion, may eventually lead to progress, it's still absurd that an "open" ebook format is effectively beholden to a single retailer like Kobo.

The average consumer isn't going to go through the hassle of figuring out how to get books from Bookshop.org or Barnes & Noble working on their device. This is improving: Bookshop.org recently announced Kobo support, expected by the end of 2026, but that doesn't fix the underlying architectural problem.

## Future Improvements That Would Be Awesome

**1. Better first-party software support** Why isn't there a Kobo app, or software from any other company, that properly manages a full ebook library? It should ship standard with the device. If funding is the concern, a tiered model works: basic features free, with premium options behind a subscription.

**2. A new ebook format architecture** Supporting handwritten notes properly will require a new ebook format, and probably stronger processors and larger batteries to go with it. To make notes genuinely transferable, they'd need to live on a separate annotation layer, decoupled from the book's own content. The catch: any change to the book's typography would immediately break the link between a note and the text it's anchored to, so the format would need to let readers select and re-anchor notes themselves when that happens.

**3. Per-book "recommended" reading settings** Some books are best read with particular formatting — margin width, line spacing, type size, independent of the device's global font settings. There's no technical reason this couldn't be built in, letting a publisher or author ship a recommended layout alongside the text itself.
