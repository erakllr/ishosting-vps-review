# ishosting review: real VPS prices, KYC checks, refund rules and who should buy

If you need a KVM VPS in a particular country, is*hosting deserves a place on your shortlist. Its six-plan range starts around $5.94–$6.99 per month depending on the billing basis and page you are viewing, with locations across Europe, the Americas, Asia and Oceania. Linux is available throughout the range; Windows and macOS availability depends on the plan and location.

It is not the provider to choose if your main concern is being able to cancel quickly and get every dollar back. Selective identity checks, tight refund terms, separately priced IPv4 addresses and location-dependent terms matter more here than the headline price.

**My verdict: a credible infrastructure provider with unusually wide geographic choice, but a poor fit for anyone unwilling to read the billing terms or provide identification when requested.** It makes most sense for buyers who already know which country, operating system and resources they need, and who keep their own backups.

**Affiliate disclosure:** links to is*hosting below are my affiliate links. If you order through them, I may earn a commission at no extra cost to you. That does not change the verdict: the refund and KYC conditions below are exactly why I would not recommend buying blind.

## is*hosting plans and prices

The standard VPS ladder has six tiers. The monthly figures below are the starting prices reported on is*hosting’s VPS pages and corroborated in 2026 pricing reviews. They are not the only prices you will see: longer billing periods, location pages and promotions can produce a different monthly equivalent.

One official US page, for example, describes Lite as **$5.94/month on an annual term**, while listing Exclusive at **$71.99/month on an annual term**. Another price check displayed Lite at $6.99 and Start at $11.99 for monthly billing. Treat checkout, after selecting your country, cycle and optional IPv4 address, as the final number.

| Plan and best use | vCPU / RAM | Storage / traffic | Published price and term | Order |
| --- | --- | --- | --- | --- |
| **Lite** — small Linux services, a VPN or a test server; Linux only | 1 core / 1 GB | 20 GB SSD or NVMe depending on offer; 2 TB traffic | From **$5.94/month**. Official US page specifies this rate for an **annual** term; monthly starting price was also listed as $5.94–$6.99 on different snapshots | [ Check Lite and current checkout price](https://ishosting.com/affiliate/ODM2NCM2) |
| **Start** — small WordPress sites, control-panel servers and entry Windows use | 2 cores / 2 GB on the general Linux page; Windows pages have also shown 1 core | 30 GB SSD; 3 TB traffic | From **$10.19/month** in the six-plan monthly ladder; another monthly price snapshot listed **$11.99** | [ Check Start configuration and price](https://ishosting.com/affiliate/ODM2NCM2) |
| **Medium** — busier websites, small SaaS apps and staging; Windows offered, and macOS is listed for UK VPS from this tier | 3 cores / 4 GB | 40 GB SSD; **unmetered** traffic | From **$21.24/month** in the standard ladder; another monthly snapshot listed **$24.99** | [ Check Medium options](https://ishosting.com/affiliate/ODM2NCM2) |
| **Premium** — larger production workloads; macOS listed from this tier on the general VPS range | 4 cores / 8 GB | 50 GB SSD; **unmetered** traffic | From **$33.99/month** in the standard ladder; another monthly snapshot listed **$39.99** | [ Check Premium options](https://ishosting.com/affiliate/ODM2NCM2) |
| **Elite** — multiple applications or heavier virtualised workloads | 6 cores / 16 GB | 80 GB SSD; **unmetered** traffic | From **$50.99/month** in the standard ladder; official US annual rate was not supplied for this tier | [ Check Elite options](https://ishosting.com/affiliate/ODM2NCM2) |
| **Exclusive** — the top standard tier for memory-heavy workloads | 8 cores / 32 GB | 100 GB SSD; **unmetered** traffic | **$76.49/month** in the standard ladder; official US page gives **$71.99/month on an annual term** | [ Check Exclusive options](https://ishosting.com/affiliate/ODM2NCM2) |

All six include KVM virtualisation, root access and a 1 Gbps network port. Weekly backups are included; daily backups are an option rather than the default on the plans described. Resource upgrades are possible, and the US page says upgrades and downgrades are handled by ticket without switching to a new server.

Two details in the table deserve more explanation than a typical comparison site gives them.

**“Unmetered traffic” does not mean an unmetered fair-use exemption from the acceptable-use policy.** The service terms place restrictions on workloads such as public proxy services, traffic relaying and other forms of network use. Check those terms if your project is anything more conventional than websites, applications or a private VPN.

**IPv4 is shown as optional on the baseline offer.** On the official US page, an additional IP is listed at **$4/month**. UK marketing also advertises up to 256 dedicated IPv4 addresses per server, but that capacity statement is not the same as saying all those addresses are free. Price IPv4 into your comparison with Hetzner, DigitalOcean, Vultr and other providers before judging the headline rate.

## The discount prices need a checkout check

A Linux VPS page has also shown Lite at **$5.64** and Start at **$9.68** with an “is*smart” pricing signal. The available material does not establish whether that signal is a subscription, an optional programme or a bundled discount. Do not budget around those two numbers until the checkout screen tells you exactly what is being charged now and at renewal.

There have been annual Lite special offers at **$71.30 per year**, including NVMe in locations such as Hungary, Brazil, Belgium, Serbia, Italy and the Netherlands, and SSD in Germany. At $5.94 per month, twelve months costs $71.28. That offer is therefore better understood as a way to lock in a particular location and storage type than as a dramatic saving.

You can [👉 open the official VPS order flow through my link](https://ishosting.com/affiliate/ODM2NCM2) and compare the monthly total with the prepaid-cycle total. Before paying, confirm four numbers on the checkout page: recurring price, billing months, included IPv4 quantity and any licence or control-panel charge.

## Locations are the strongest reason to buy

The broad VPS marketing lists **42 Tier 3+ data centres in 40 countries across five continents**. Location summaries using city counts have listed 45 cities, while one third-party grade page counted 42 cities and 37 countries. These are different ways of counting infrastructure, and the list can change; use the country and city selector rather than treating one global total as a guarantee that a specific facility is available for your configuration.

Examples from the published location list include:

- **United States:** New York, Chicago, Los Angeles, Tampa and Dallas. Official US material states that these five facilities have SOC 2, SOC 3, PCI-DSS and ISO 27001 certifications. Tampa and Dallas can be useful for routing toward Latin America, though you should still measure latency from your own users’ networks.
- **United Kingdom:** London and Manchester, with both Linux and Windows options and local UK billing presented on one account.
- **Europe:** Frankfurt, Amsterdam-region options through the Netherlands listing, Tallinn, Helsinki, Paris, Madrid, Milan, Warsaw-region options through Poland’s Gdansk listing, Vienna, Prague and others. There are also less commonly served locations such as Belgrade, Sofia, Budapest and Bucharest.
- **Latin America and other regions:** São Paulo, Buenos Aires, Querétaro, Lima, Santiago and Cota appear in published location lists, alongside Tokyo, Hong Kong, Singapore, Dubai, Almaty, Sydney and others.

This is more than a badge-counting exercise. If your users are in Serbia or Brazil, infrastructure in the same country can be more valuable than a cheaper two-core server elsewhere. is*hosting also advertises free project migration, which helps when moving an existing server rather than starting from an empty image. Confirm what the migration covers and whether your current provider can supply the access and backup files required.

For US-hosted data, the official page states that the server falls under US jurisdiction, including applicable federal and state rules. Buyers with GDPR-only data-residency requirements should choose an appropriate European location instead; official material refers to 22 EU locations and says locations can be managed under one account and bill.

## Windows, macOS and RDP: check the exact configuration

Linux is the straightforward part of this range. Windows needs more care.

General VPS material puts Windows from **Start**, while the dedicated UK page describes Windows starting at **$20/month for a licensed copy** on Start. That $20 is a licensing figure shown on the UK page, not a complete Windows VPS price to add to a plan without checking the checkout breakdown.

The core-count inconsistency is real. The general plan ladder gives Start **2 cores**, Medium **3**, Premium **4**, Elite **6** and Exclusive **8**. Windows-specific material has shown the same plan names and memory with **1, 2, 3, 4 and 6 cores** respectively; a separate price table also listed Windows Start and Windows Medium at one and two vCPU, with 30 GB and 40 GB disks.

Do not infer the Windows specification from the Linux row. Confirm vCPU count, disk size, licence inclusion and monthly renewal price for the exact Windows order.

macOS availability is likewise page-dependent: general range material lists it from Premium, while the UK page says it is available from Medium. Check your chosen country before planning a macOS workflow around this provider.

The Windows pages advertise remote desktop access, but the product is still a Windows VPS rather than a specially labelled RDP-only retail package. One user review reported ordering “RDP”, receiving a VPS and having to ask support to enable VNC. That is a single account, not proof of a general policy, but it is a good reason to ask support two specific questions before ordering: which remote-access method is enabled at delivery, and is Windows Server licensing included in the displayed total?

Licence fees are treated harshly in the refund policy. Windows Server and other licence charges have been described as non-refundable, so a mistaken OS choice can be expensive.

## KYC is selective, but the 72-hour deadline is serious

is*hosting does not promise that every customer will undergo identity verification. Its KYC process is risk-based. Geography, payment method, usage patterns and anti-money-laundering alerts are among the factors that can trigger it.

If verification is requested, published guidance points to:

- government-issued photo ID;
- proof of address dated within the last 90 days;
- a selfie;
- completion within **72 hours**.

This is the part of the buying decision I would take most seriously. A number of negative reviews centre not on server speed but on being asked for documents and being unhappy with the refund outcome when they declined. One December 2026 Trustpilot reviewer explicitly wrote that refusing KYC left them without a refund. Another user reported an account being blocked after sending a card photograph, which illustrates why you should follow the official secure verification flow rather than emailing card images to arbitrary addresses.

There is a fair counterpoint in user feedback. One detailed reviewer said automated verification failed because of regional document restrictions, and a support agent resolved it manually in one ticket after about eight hours. That is an individual experience, not a service-level guarantee, but it suggests that responding promptly and using a ticket can work better than simply abandoning the order.

If you would not be comfortable supplying ID and proof of address to an Estonian company under its published privacy and payment rules, do not place the order on the assumption that verification “probably won’t happen.”

## Refunds are narrower than many hosting buyers expect

is*hosting does not operate like the shared-hosting brands that advertise a simple 30-day money-back guarantee on VPS products.

The published policy distinguishes between a statutory withdrawal right and a goodwill refund. A goodwill refund is reviewed individually and granted solely at the company’s discretion. Separate third-party readings of the policy describe a **14-day withdrawal right for eligible EU consumers**, with **up to 25% deductible in the first month**. Conditions can differ by product, billing period, location and payment method.

Prepaid discounted terms need special attention. The policy has an early-cancellation section for services bought for more than one month at a discount tied to that commitment. Its logic is straightforward: you received a lower price in exchange for keeping the service for the full period. Cancel early and you should not assume the unused months will be returned in full at the discounted rate. The policy also calculates certain first-month deductions using the first month’s share of what was actually paid after discounts, spread across the purchased period, including promotional months.

Other points to budget for:

- Refunds are generally returned to the original payment method, although an alternative can be approved after verification.
- Windows Server and other licence fees are described as non-refundable.
- Crypto payments have been reported as excluded from refunds in some circumstances; do not use cryptocurrency to make a first purchase unless you are comfortable losing that refund route.
- Add-on products can have their own refund treatment, so a VPS refund does not automatically cover every licence or extra on the invoice.
- A remaining monetary balance is not the same thing as an automatically refundable amount. Account-closure terms distinguish between balance availability and eligible unused monetary funds.

The safe assumption is simple: **treat a VPS purchase as non-refundable until the exact order page tells you otherwise.** Ask a pre-sales or billing ticket to confirm the refund position for your country, term, payment method and OS in writing.

## Free trial and support: useful, but not unconditional

You may find third-party listings advertising a free trial and a 14-day refund window together. They are not interchangeable promises.

Published trial terms describe a trial **available on request through a billing ticket**, with **SMS verification**, lasting up to **seven days on Linux** and **24 hours on Windows**. It may be refused. It is therefore more accurate to describe is*hosting as sometimes offering a requested trial than as offering an instant, guaranteed free VPS to everyone.

Support is advertised around the clock, with tickets and live chat listed by one grading service, while the official US page specifically promises ticket-based support 24/7/365. Response times depend on severity, with critical infrastructure issues prioritised. HostAdvice’s older review criticised the lack of live chat, showing that channel availability has changed or varies by source; tickets are the channel I would rely on for a contractual record.

There are also managed-administration extras. The official US page lists VIP administration at **$30/month**, with the base service described as standard administration rather than fully managed hosting. Do not confuse free basic server administration with an engineer taking responsibility for every application, update and migration on your machine.

## Uptime, backups and renewal: where surprises happen

General marketing frequently states **99.99% uptime** with a basic SLA. The official UK page translates that into less than about 53 minutes of potential downtime per year. However, US VPS material has also stated **99.9% Basic SLA**. A 99.9% allowance is roughly 43.8 minutes per month, not 53 minutes per year. Check the SLA attached to your exact product and location, and read how compensation is claimed. One grading service noted a 99.99% promise with no service credits, so an uptime headline should not be read as an automatic refund guarantee.

Weekly backups are included and described by the provider as encrypted. They can be restored, but included backups should not be your only copy. Daily backups are listed on the official US page at **$5/month**. Daily-backup retention of up to 30 days has appeared in USA VPS documentation; confirm retention, restore procedure and where backups are stored for your plan. Keep an external copy of databases and irreplaceable files.

Billing deserves the same care. The payment rules say the provider does **not use a conventional recurring-payment system**, and customers are advised to monitor invoices and account balances. For VPS services:

- nonpayment can lead to disconnection after **72 hours**;
- removal can follow after **30 days**, or earlier if necessary;
- a **10% late-payment penalty** is listed after 15 days of delay.

Some US and US2 dedicated-server series have a different schedule, with invoices issued and payable 15 days before the rental period ends and disconnection possible on the final day. Do not apply the VPS timing to a dedicated server.

This billing model explains why “it renewed unexpectedly” is not the only renewal risk. The opposite can happen too: you forget an invoice because you expected automatic charging, and the server is disconnected. Use calendar reminders, keep a valid payment method and do not leave your only backup on the machine you are trying to keep alive.

## Performance and real user feedback

The published review evidence is mixed but usable if you do not confuse sentiment with monitoring data.

On Trustpilot’s ishosting.com profile, the rating was **4.2 from 283 reviews** in the latest profile snapshot. Positive reviews repeatedly mention fast setup, stable servers, straightforward control panels, reasonable prices and helpful support. The provider replies to many reviews, including critical ones, which at least makes some disputes visible.

The critical reviews are equally specific:

- KYC requests and refund disputes.
- Accounts or orders affected by verification and security rules.
- Slow servers or weak after-sales experiences.
- Network and location problems: one reviewer reported a Turkey VPS appearing as Latvia in Google and suffering constant packet loss.
- A severe Windows case in which an Elite NVMe Ryzen VPS reportedly rebooted roughly every five minutes from day one. The reviewer said the ticket remained open after 36 hours and described the proposed response as an upsell. That is an allegation in one review, not a measured failure rate.

G2’s sample is far too small for a firm conclusion: **3.5/5 from three reviews**. It includes praise from a long-term user and complaints about attitude and a blocked account. Read that as evidence of polarised experiences, not as a reliable uptime statistic.

There is one useful published technical test. HostAdvice tested a Medium Linux NVMe configuration with three Xeon cores at 2.60 GHz, 4 GB RAM, 40 GB NVMe and Ubuntu 22 x64. It reported:

- CPU result: **480.44 events per second**;
- disk write performance: **2,760 IOPS** and **10.8 MiB/s**;
- average write latency: **360.82 microseconds**;
- 99th-percentile write latency: **619 microseconds**;
- **96.73%** of write operations completing in under 500 microseconds.

Those numbers suggest efficient storage behaviour for ordinary web and database workloads, with relatively little CPU consumed by the I/O operation. They do not prove how every Lite server, Ryzen option or overseas location performs, and a single fio test cannot establish network quality. The packet-loss complaint and the reboot complaint are reminders that location and individual host health still matter.

## Who should buy, and who should look elsewhere

**Buy from is*hosting if you fit one of these situations:**

- You need infrastructure in a specific country and your preferred large cloud provider does not have a facility there.
- You want root access, KVM isolation and a Linux VPS without paying for a managed platform.
- You are deploying staging environments, regional test instances, small SaaS services or isolated client projects.
- You need several locations managed under one account.
- You are prepared to handle invoices yourself, maintain an external backup and comply with a document check if asked.

**Choose another provider if any of these is a deal-breaker:**

- You want a guaranteed refund simply because the server “isn’t for you.”
- You refuse identity verification under any circumstances.
- You want a fully managed application platform, tutorials and support for the application stack rather than root-level server access. Cloudways or similar managed services are closer to that requirement.
- You want mature developer documentation, standardised global specifications and very predictable plan comparisons. DigitalOcean and Vultr are strong candidates to price alongside is*hosting.
- Your priority is the lowest infrastructure cost in major European or US locations. Hetzner deserves a direct comparison; evaluate its exact IPv4, traffic, backup and location charges rather than comparing only base prices.
- You need residential or ISP IP addresses. is*hosting VPS addresses are datacenter IPs, and the provider does not sell this VPS range as a residential-IP product.
- Your workload involves public proxies, traffic relaying, mass email or streaming distribution without first clearing the acceptable-use rules. OVHcloud is also worth comparing where network protection and dedicated-server breadth matter.

For a straightforward self-managed VPS, the practical shortlist is often DigitalOcean, Vultr, Hetzner, Linode/Akamai and is*hosting. is*hosting wins that comparison mainly when its country list, Windows/macOS availability or a specific regional offer solves a problem the others do not. It should not win merely because a promotional monthly equivalent looks a few dollars lower after annual prepayment.

## My buying checklist

1. Select the **exact country and city**; do not assume every plan exists in every location.
2. Compare the full price for **one month and for the longer prepaid term**, including the renewal figure.
3. Confirm **vCPU count** on Windows plans, since published pages disagree.
4. Check whether **Windows licensing or macOS availability** is included and what it costs at renewal.
5. Price **IPv4**, daily backups and any control panel separately.
6. Confirm the **SLA for that country**, not just the global 99.99% marketing line.
7. Ask support about **refund eligibility and KYC** before paying, especially if paying by crypto.
8. Keep a payment reminder and an **external backup**; do not rely on provider-held backups or assumed auto-renewal.

If those checks line up with what you need, [👉 view current is*hosting plans and place your order here](https://ishosting.com/affiliate/ODM2NCM2). I would start with the smallest plan that genuinely fits the workload, verify its performance from your users’ locations and test a restore before trusting it with production data. For buyers who want geographic reach and can accept strict commercial rules, that is a sensible way to use is*hosting without turning a cheap monthly headline into an expensive surprise.
