---
layout: post
title: "October 19-23, 2026: FDIC Intro to Telecom and Networking"
date: 2026-10-19
password: depository
---
This page links to resources that might be interesting or useful during class. **It's not an assignment and nothing here is required reading.** But as we move through the week, I'll post links related to class topics, assignments, and other interesting nuggets.

- My email is [matt@hillvt.com](mailto:matt@hillvt.com), you can call or text me on 802 899 0704 anytime for help.
- Here's **[the class PowerPoint file](https://class.hillvt.com/assets/FDIC-ITT-Oct26.pptx)**.
- And here is the deck of **[exercise topologies](https://class.hillvt.com/assets/Bank-Topologies.pptx)**

### Monday October 19

- When's the last time you saw a **[fax machine at a bank](https://ramp.com/leading-indicators/faxing-into-the-future)**? Fax is old tech, but persists. Why do you think that is?
- You may find the story of **[Claude Shannon](https://www.historyofdatascience.com/claude-shannon/)** interesting. His work made modern data communications possible. If you prefer your history in movie form, there is a cute **[short documentary](https://thebitplayer.com/)** about him. You needn't watch the whole thing (**[it's on Amazon Prime](https://www.amazon.com/Bit-Player-John-Hutton/dp/B08D2TXKSX/ref=sr_1_1?crid=3E4Z8DHU6MWW9&keywords=bit+player+movie&qid=1670604926&sprefix=bit+player+movie%2Caps%2C266&sr=8-1)** if you want to), but you might find at least **[the trailer](https://www.youtube.com/watch?v=E3OldEtfBrE)** interesting. Where did you think Anthropic **[got the name for their AI](https://claude.ai/new)**? (that last link may be broken for you, sorry.)
- If you're bored by history, that's a shame, but just know that Claude S is the guy who figured out that **[we should use bits](https://en.wikipedia.org/wiki/A_Mathematical_Theory_of_Communication)** to process, store, and communicate information. It might seem obvious now, but it was quite revolutionary in 1948. **How do you think Shannon's work might have influenced how banks operate today?**
- Remember that ~~great~~ horrible day in October 2021 when all of Meta's properties (meaning Facebook/Insta/WhatsApp/etc) disappeared from the internet for about 6 hours? **[This is why that happened.](https://blog.cloudflare.com/october-2021-facebook-outage/)** The article is pretty detailed, and you probably won't grok it all quite yet, but a quick scan might give you some ideas. By the time we're through with class, you'll know enough to understand most of it. **What if it had not been Meta, but a Core Banking Service Provider who had suffered this fate?** Could that happen?

### Tuesday October 20

- I mentioned a couple of subreddits that hightlight particularly **[perfect](https://www.reddit.com/r/cableporn/)** and **[awful](https://www.reddit.com/r/cablegore/)** cabling jobs. Be aware, it's Reddit so they're not exactly rated G. My favorite is the one called **[What 'not my problem' looks like after 25 years.](https://www.reddit.com/r/cablegore/comments/1x49dpb/what_not_my_problem_looks_like_after_25_years/)**
- Here's the site I shared regarding the **[cost of some large outages](https://outagecost.com/case-studies)**.
- **[Amazon Sidewalk](https://en.wikipedia.org/wiki/Amazon_Sidewalk)** is either awesome or evil, depending whom you talk to. Consumer Reports has a guide that **[seems even-handed](https://www.consumerreports.org/electronics/wireless-networking/pros-and-cons-of-amazon-sidewalk-network-plus-how-to-opt-out-a9048278100/)**.
- Speaking of the Physical Layer, AWS data centers in Bahrain **[were struck by missles](https://www.independent.co.uk/news/world/middle-east/iran-amazon-data-centers-warfare-b2950213.html)** in the early phases of the current US-Iran war.
- Here's the homepage of my little ISP in Northern Vermont: **[Mansfield Community Fiber](https://mcfibervt.com)**. Is there any risk in a small bank using a startup ISP like ours, and not, say, AT&T, Verizon, or Comcast?
- Dinner tomorrow (Wednesday) is at **[Xi'an Famous Foods](https://www.xianfoods.com/)**. The local one is **[here](https://maps.app.goo.gl/q9H2KTvU9aFG2ZE4A)**. Let's plan to meet in the SRC lobby at 6pm, it takes about 30 mins to walk over.
- Here's the **[What is my IP?](https://whatismyip.com)** website, useful to see what your external (public) IP address is.
- I've found a better version of **[The IP header](https://d2cest1yk6hx2d.cloudfront.net/uninets-001/store/1052/Blogs/ipv4-header-format/ipv4-header-format.JPG)** format diagram in case you want to know what's in there...
- This is the extension that adds an icon to indicate whether the current page was fetched using IPv4 or IPv6: **[IPvFoo](https://chromewebstore.google.com/detail/ipvfoo/ecanpcehffngcegjmadlcijfolapggal?pli=1)**. The link here goes to the Chrome store, which only works for Google Chrome. It's available for other browsers too, just google "ipvfoo browsername" if you use a different one.
- The network demo site that I showed you today mostly uses **[Ubiquiti](https://ui.com/)** equipment. It's good stuff, and *tons* cheaper than traditional vendors.

### Wednesday October 21

- Hashes are cool. Eduardo shared **[this awesome site](https://coddy.tech/tools/hash-generator)** that lets you make your own.
- **Exercise Time!** Work with your table-mates to find a SD-WAN solution for your $500mm bank:
  - Table 1: Cisco (and/or Meraki)
  - Table 2: Sophos
  - Table 3: Ubiquiti
  - Table 4: Fortinet
  - Table 5: Sonicwall
  - What is their solution? What does it claim to do? Are their any neat features beyond the obvious? What does it cost? (you may not be able to answer this last one, but Google around a bit to see what you can find...)
  - What would you think if a bank you examined had your solution?
- If you want to learn more about cryptography, I have two resources for you:
  - **[The Manga Guide to Cryptography](https://nostarch.com/mangacrypto)**. Don't be fooled, it will wreck your brain.
  - **[Applied Cryptography](https://www.schneier.com/books/applied-cryptography/)**. BS is the OG of cryptography. His site is a scream, too.
- I think **[DownDetector](https://downdetector.com)** is the easiest way to answer the question: "Is it me, or is it them?"
- Last night's news about the TLS problem caused by eMudhra has recieved a lot of attention from two of my favorite sites: **[Ars Technica](https://arstechnica.com/security/2026/10/the-internet-goes-on-high-alert-after-discovery-of-8-compromised-tls-certs/)** and **[The Register](https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312)**.
- I mentioned early in the day that there were recent efforts to **[limit the maximum lifetime of TLS certificates](https://www.theregister.com/security/2025/04/14/ssl/tls-certificates-will-last-47-days-max-by-2029/463450)**. They will be down to 47 days by 2029.
- We briefly discussed Virtual Machines vs Containers. **[This article from Free Code Camp](https://www.freecodecamp.org/news/docker-vs-vm-key-differences-you-should-know/)** does a good job of differentiation with some extra details too.

### Thursday October 22

- Here's **[a list of public DNS servers](https://www.lifewire.com/free-and-public-dns-servers-2626062)** from Lifewire with interesting additional information about some of them.
- They're a vendor, but that doesn't make them evil! **[This explainer from Akamai](https://www.akamai.com/glossary/what-is-dns-security)** about DNS security is a good cheat sheet and jumping-off point for further study.
- The Internet Society (again) has a great guide to **[TLS and why you should care about it](https://www.internetsociety.org/deploy360/tls/basics/)**. Cloudflare also has **[a pretty good TLS guide](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/)**.
- Bruce Schnier is the God Daddy of Internet Cryptography and many other topics. **[His web site](https://www.schneier.com/)** is very worth some perusing.
- There are many, many online treatments of cryptography topics. Here are a few decent ones:
  - **[Symmetric vs Asymmetric Encryption](https://www.techrepublic.com/article/asymmetric-vs-symmetric-encryption/)**
  - **[Public Key Infrastructure](https://www.fortinet.com/resources/cyberglossary/public-key-infrastructure)**
  - I must admit I love Cloudflare. Explainers like these, on **[Public Key Cryptography](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/)** and **[SSL Certificates](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/)**, are a big part of why I feel that way.

