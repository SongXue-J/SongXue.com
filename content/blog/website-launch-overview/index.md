---
title: "How This Website Goes Live: A Technical Architecture Overview"
date: 2026-10-20
categories: ["tools-tips"]
tags: ["Website Deployment", "DNS", "Hugo", "Netlify", "Cloudflare", "Explainer"]
description: "The complete journey from Markdown to a browser, explained with minimal jargon: what building, hosting, DNS, HTTPS, and search indexing each do, and why GitHub, Netlify, and Cloudflare play different roles."
---

{{< callout type="error" emoji="🤖" >}}
**AI disclosure**: The outline of this article was determined by the author. AI tools (Claude and DeepSeek) assisted with drafting the initial manuscript, Chinese–English translation, and formatting. The author has reviewed all content and takes final responsibility for its accuracy.
{{< /callout >}}

If you open web pages every day but have never wondered *why* they open, this article is for you.

The first time most people see words like DNS, CNAME, CDN, and TLS, the reaction is: what does this have to do with me? Every word in the tutorial looks familiar, but together they make no sense.

So I split the topic into two parts. **This overview is the "basics" article**: it explains only where web pages come from, how a domain finds them, and why several services have to cooperate. **[The technical handbook]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}) is the "advanced" article**: it covers the actual commands and parameters. You can finish the basics first and then start building, or jump straight to the handbook and come back here when you get stuck.

You do not need to learn programming first, and you do not need to memorize any commands. After reading this, you should at least be able to tell whether a broken website is a domain problem, a hosting problem, or a content problem.

<!--more-->

## 1. The Whole Flow in One Diagram

Start with the big picture:

```text
Markdown you write
      │
      ▼
Hugo "prints" text and templates into web page files
      │
      ▼
GitHub stores the source and every change
      │
      ▼
Netlify hosts the pages and distributes them
      │
      ▼
Cloudflare points the domain to Netlify
      │
      ▼
A visitor opens your site in a browser
```

These are not five pieces of software. They are five **roles**. Each role does one job, and together they complete a single "launch".

{{< callout type="info" >}}
**If you remember only one thing**: a website is not something you "buy". It is assembled from four layers: content, code, hosting, and domain. Every concept below can be placed back into this diagram.
{{< /callout >}}

## 2. Who This Guide Is For and What You Will Be Able to Do

This article is written for three kinds of readers:

- People who want a personal blog but were scared off by words like "server, DNS, CDN, deployment".
- People who already use a website builder but have no idea what happens behind it.
- People who need to talk to technical colleagues and want to understand what "the DNS record has not propagated" or "the certificate was not issued" actually means.

Reading time is about 20–30 minutes. When you finish, you should be able to:

1. Explain in your own words what a domain, DNS, hosting, building, and HTTPS each are.
2. Tell roughly which layer is broken when "the website will not open".
3. Open the technical handbook and follow its steps without fear.

If your time is limited, at least read Sections 5, 6, and 7. They answer "how a page gets opened", "how content goes live", and "whom to suspect when something breaks". Those three sections are the skeleton of the whole article.


<a id="analogy"></a>

## 3. An Analogy: Writing, Printing, Warehousing, and an Address

Building a website is much easier to understand if you think of publishing a book.

| In the real world | On a website | In one sentence |
|---|---|---|
| Writing a manuscript | Writing Markdown | The text inside the book |
| Typesetting and printing | Building with Hugo | Designing the layout and binding the manuscript into a book |
| Warehouses and bookstores | Hosting with Netlify | Putting copies everywhere so readers can pick one up |
| A street address | The domain | The "name" others use to find you |
| A phone book | DNS | Translating a name into a concrete address |
| An anti-counterfeit ID | A TLS certificate | Proving "this really is the place you meant to visit" |

The most important use of this analogy is to separate two things:

- **A domain is not a website.** A domain is only a name, like a bookstore's street number. Whether there are books inside depends on hosting.
- **DNS is not a server.** DNS is only a phone book. It tells you *where to look*; it does not hand you the book.

So "I bought a domain but the website will not open" is completely normal. You only have a street address; you do not have a bookstore yet.

<a id="static-site"></a>

## 4. You Are Not Writing Web Pages—You Are Writing the Raw Material

The Markdown you write in an editor is "plain text with a little markup". For example:

```text
## This is a level-two heading

This is ordinary text; **bold** only needs two asterisks on each side.
```

It does not look like a web page, but Hugo can read it. **Hugo is a static site generator**—think of it as "a tool that turns Markdown into web pages ahead of time". It takes:

- the Markdown content you wrote, and
- the templates and styles provided by a theme,

and "prints" them together into HTML, CSS, and JavaScript files that a browser can open directly.

{{< callout type="info" >}}
**What is a static website?** The pages are generated and saved as-is before anyone visits them (exactly like this site). It is like a ready-made cake on a supermarket shelf: grab it and go. A dynamic website is more like a restaurant that cooks to order—every visit queries a database and assembles the page on the spot.
{{< /callout >}}

The advantages of a static site are speed, low cost, security, easy backups, and the ability to manage all content with Git. The trade-off is that features requiring on-the-spot computation, such as comments and search, usually need an external service rather than static files alone.

When you are ready to build, see the handbook sections on [setting up Hugo + Hextra locally]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-setup) and the [bilingual content model]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-content).

<a id="visit-flow"></a>

## 5. What Happens During a Single Visit

When a visitor types your domain into a browser, roughly five things happen:

```text
You type www.example.com
        │
        ▼
The browser asks DNS: which IP does this domain map to?
        │
        ▼
DNS returns the hosting provider's IP (like consulting a phone book)
        │
        ▼
The browser establishes an HTTPS connection with the server (verifying the certificate)
        │
        ▼
The hosting provider returns the page files from a nearby CDN node
        │
        ▼
The browser renders HTML/CSS into the page you see
```

### 5.1 What DNS Actually Does

DNS is the internet's **phone book**. People remember `www.example.com`; machines only understand IP addresses. DNS translates the former into the latter.

This phone book is not a single book; it is hierarchical: root name servers → top-level domain (`.com`) servers → authoritative name servers. The process resembles parcel sorting: first the province, then the city, then the street, and finally the house number.

If DNS cannot find an answer, the browser shows "server not found" or `NXDOMAIN`. The web page itself may be perfectly fine; there is simply no entry in the phone book.

### 5.2 What HTTPS and Certificates Actually Do

HTTPS is the encrypted version of HTTP. A **TLS certificate** is like a website's anti-counterfeit ID: it is issued by a trusted authority, proves that "the server you connected to really belongs to this domain", and encrypts the traffic.

Certificates are usually issued for free by authorities such as Let's Encrypt, and a hosting provider can complete the process automatically once DNS is correct. If a certificate expires or does not match the domain, the browser shows an "insecure" warning.

### 5.3 What a CDN Actually Does

A **CDN** is a "content delivery network". Think of it as a set of local warehouses: website files are copied to nodes closer to visitors, so visitors do not have to travel to headquarters every time.

{{< callout type="info" >}}
**If you remember only one thing**: DNS only gives directions; the page content comes from the hosting provider. If the domain will not open, check DNS first. If DNS is fine but the page returns 404, check hosting and deployment.
{{< /callout >}}

For the concrete DNS and certificate configuration, see the handbook section on [connecting a Cloudflare domain]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-domain).

<a id="publish-flow"></a>

## 6. What Happens During a Publish

There is also a pipeline between writing a new article and a visitor seeing it:

```text
You write Markdown
      │
      ▼
Hugo generates the page files locally
      │
      ▼
The source is synchronized to GitHub
      │
      ▼
GitHub tells Netlify: "there is a new version"
      │
      ▼
Netlify pulls the source and regenerates the pages
      │
      ▼
The new files are distributed to CDN nodes
      │
      ▼
Visitors see the new content
```

Three groups of terms are easy to confuse here:

| Term | What it does | Analogy |
|---|---|---|
| Build | Turns Markdown + templates into page files | Typesetting and printing the manuscript into a book |
| Commit / push | Records changes in Git and synchronizes them to GitHub | Archiving the manuscript and mailing it to the publisher |
| Deploy | Puts the newly generated pages online | Distributing the new edition to bookstores nationwide |

{{< callout type="info" >}}
**If you remember only one thing**: you edit the "raw material"; what goes online is the "finished product". Every publish is another round of printing and restocking.
{{< /callout >}}

For the exact commands and automatic deployment configuration, see the handbook sections on [build and Git]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-git) and [Netlify hosting]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-netlify).

<a id="roles"></a>

## 7. Four Roles and What Each One Owns

| Role | Responsible for | Not responsible for | Typical symptom when it breaks |
|---|---|---|---|
| GitHub | Storing source, recording versions, triggering deployments | Hosting web pages | Push fails; Netlify never receives the new version |
| Netlify | Building, hosting, CDN, TLS certificates | Registering domains | Site returns 404, certificate error, build failure |
| Cloudflare | Registering domains, managing DNS | Storing page content | Domain will not open, `NXDOMAIN`, DNS not propagated |
| Google | Indexing pages and showing search results | Hosting the website | The site opens but cannot be found in search |

When something goes wrong, make three checks first:

1. **Can the domain resolve to an IP?** No → look at Cloudflare/DNS first.
2. **Does `*.netlify.app` open?** No → look at the Netlify build and deployment.
3. **Does `*.netlify.app` open but the real domain does not?** → Most likely a DNS record or certificate problem.

{{< callout type="info" >}}
**If you remember only one thing**: do not start by changing configuration. First determine which layer is broken. Only one of the four layers is usually at fault; the other three are innocent.
{{< /callout >}}

For the concrete operations of each role, see the handbook sections on [Netlify hosting]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-netlify), [connecting a Cloudflare domain]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-domain), and [SEO]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-seo).

<a id="glossary"></a>

## 8. A Small Glossary

The terms below will recur throughout the handbook. Each gets one sentence and one analogy, without chasing rigorous definitions.

### 8.1 Content and Build

| Term | In one sentence | Analogy |
|---|---|---|
| Static website | Page files generated before anyone visits | Off-the-shelf supermarket goods |
| Markdown | Plain text with simple formatting markup | A manuscript with annotations |
| Theme | A collection of templates that determines the site's appearance | A book's layout and cover |
| Build | Turning Markdown and a theme into web pages | Typesetting and printing |
| Static site generator | A tool that performs the "build", such as Hugo | A printing press |

### 8.2 Version Control

| Term | In one sentence | Analogy |
|---|---|---|
| Repository | A directory holding all project files and history | A studio with a filing cabinet |
| Commit | A saved snapshot with a note | A game save |
| Branch | An independent line of changes | A parallel draft |
| Push | Synchronizing local commits to a remote repository | Mailing the manuscript to the publisher |
| Deploy | Putting a new version online | Restocking bookstores with a new edition |

### 8.3 Hosting and Networking

| Term | In one sentence | Analogy |
|---|---|---|
| Hosting | A service that stores and serves page files | Bookstores and warehouses |
| CDN | A network that copies files to nodes everywhere | Nearby warehouses |
| Domain | The human-readable name of a website | A street address |
| Registrar | An organization that sells and manages domains | The office that issues street numbers |
| DNS | The system that translates domains into IP addresses | A phone book |
| NS (nameserver) | A server responsible for answering DNS queries for a domain | The department that maintains the phone book |
| A record | A record mapping a domain → IPv4 address | "This name corresponds to this address" |
| CNAME | An alias record mapping a domain → another domain | "For this alias, look up that name" |
| Apex domain | The main domain without `www` | The building's front entrance |
| TTL | The cache lifetime of a DNS record | How often the phone book is updated |
| HTTPS / TLS | Encrypted and identity-verified web traffic | A tamper-evident sealed envelope |
| Certificate | An electronic file proving a website's identity | An anti-counterfeit ID |
| Let's Encrypt | An organization that issues certificates for free | A free ID office |

### 8.4 SEO and Indexing

| Term | In one sentence | Analogy |
|---|---|---|
| Indexing | A search engine storing a page in its database | Library cataloging |
| SEO | Practices that make a page easier to find in search | Making a book easier to find |
| sitemap | A list telling search engines "which pages I have" | A bookstore catalog |
| robots.txt | A file telling crawlers "what may and may not be crawled" | A notice on the warehouse door |
| canonical | Telling search engines "which URL is the authoritative version" | A book's official edition |
| GSC | Google Search Console, a tool for checking indexing and search performance | A bookstore's sales report |

To check parameters quickly, see the handbook's [parameter cheat sheet]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-params). To see the operation behind each term, see the handbook's [SEO chapter]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-seo).

<a id="cost"></a>

## 9. What This Setup Costs in Money and Time

**Money**: GitHub, Netlify, and Cloudflare DNS all have free tiers, which are usually enough for a personal blog. The only unavoidable cost is the annual domain fee. A typical `.com` domain costs a few dozen to a little over one hundred RMB per year, depending on the registrar and promotions.

**Time**: Once you know the workflow, going from zero to live takes about 1–2 hours. For your first attempt, set aside half a day, because DNS propagation and certificate issuance both require waiting, and troubleshooting takes extra time.

**Hidden cost**: You need to spend a little time understanding the basics of Markdown, Git, and DNS. The good news is that once you understand these concepts, switching themes or hosting providers does not require relearning them.

{{< callout type="info" >}}
**If you remember only one thing**: most of the money goes to the domain, and most of the time goes to the first round of understanding and troubleshooting. After that, publishing a new article takes only a few minutes.
{{< /callout >}}

<a id="why-stack"></a>

## 10. Why This Stack Divides the Work This Way

You may ask: why not let one service do everything?

You can, but the division of labor has advantages:

- **Hugo**: fast generation, no database, content stored as ordinary files, easy to back up and migrate.
- **GitHub**: every change has history, broken changes can be rolled back, and future collaboration is easier.
- **Netlify**: once connected to GitHub, a push builds and deploys automatically, and it also handles the CDN and HTTPS certificates.
- **Cloudflare**: handles domain registration and DNS. It does not host pages, but it is the first stop for visitors trying to find you.

The trade-off is that with more services, troubleshooting requires determining "which layer is broken". But once you remember the four-layer architecture, that is not hard.

{{< callout type="info" >}}
**If you remember only one thing**: every layer is replaceable. Swap Netlify for another host, or Hugo for another generator; the thinking at the other layers stays the same.
{{< /callout >}}

The [four-layer architecture cheat sheet]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-architecture) at the start of the handbook can serve as a map you return to anytime.

<a id="misconceptions"></a>

## 11. Common Misconceptions

| Misconception | Reality |
|---|---|
| "A GitHub repository is GitHub Pages" | A repository only stores code; GitHub Pages is a separate hosting service. This site uses Netlify. |
| "Cloudflare hosts my website" | Cloudflare mainly manages the domain and DNS; the page content lives on Netlify. |
| "Once I buy a domain, the website will open" | You still need hosting, deployment, and correct DNS records. |
| "HTTPS is generated by the website itself" | Certificates are issued by trusted authorities, usually automatically by the hosting provider. |
| "Submitting a sitemap means instant indexing" | Indexing requires crawling and processing, usually days to weeks. |
| "Going live means it can be found in search" | Going live only means it can be accessed; being indexed is a separate matter. |
| "Static websites cannot have comments or search" | They can, through external services—just not through on-the-spot server computation. |

<a id="reading-path"></a>

## 12. How to Read Next

I suggest this order:

1. **Finish this overview first**, and make sure you can explain each layer in one sentence.
2. **Open [the technical handbook]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}) and work through it in order**: preparation → setup → content → Git → Netlify → Cloudflare → acceptance → SEO.
3. **Verify after every step**. Do not do everything at once and then troubleshoot.
4. **When stuck, check the troubleshooting table first**, then go back and confirm which layer is broken.

| What you want to do | Which handbook section to read |
|---|---|
| Build the site locally | [Setting up Hugo + Hextra locally]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-setup) |
| Write bilingual articles | [The bilingual content model]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-content) |
| Push code to GitHub | [Build and Git]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-git) |
| Deploy to Netlify | [Netlify hosting]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-netlify) |
| Connect a Cloudflare domain | [Connecting a Cloudflare domain]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-domain) |
| Check whether it is really live | [Launch acceptance checklist]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-verify) |
| Get indexed by search engines | [SEO chapter]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-seo) |
| The site will not open or the certificate errors | [Troubleshooting]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-troubleshooting) |
| Look up parameters quickly | [Parameter cheat sheet]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}#tech-params) |

{{< callout type="info" >}}
**If you remember only one thing**: the overview builds the map; the handbook walks the road. When lost, return to the map. Do not look for steps in the map, and do not memorize principles in the handbook.
{{< /callout >}}

## 13. Summary in Three Sentences

By now you understand how a website works better than most people who only know how to click "Next". Next, go to [the technical handbook]({{< relref "blog/hugo-hextra-netlify-cloudflare" >}}) and start building.
