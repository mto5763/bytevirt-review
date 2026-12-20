# Is ByteVirt Legit? A Real US LLC, a 7-Day Refund Window, and $8.80/Year Entry — Every Plan, the Year-2 Cost, and Five Limits Buried in the ToS

ByteVirt is a real company. It trades as **ByteVirt LLC**, registered at 117 S Lexington Street STE 100, Harrisonville, Missouri, has sold VPS since 2023, and its domain has been registered since January 2023 on a term running to 2030. It also publishes a terms-of-service page with an actual refund clause and a help-centre article that lists every case where that refund does not apply.

It is equally true that ByteVirt is a one-person operation with no SLA, fair-share CPU, a hard 1 Mbps throttle after your traffic allowance runs out, and a **no-refund rule on the NAT and promotional plans** that most first-time buyers pick. Whether that combination is acceptable depends entirely on how much money you are about to send them and what you expect to happen when something breaks.

> **Most readers should start small.** The NAT-512-KVM at **$8.80/year** (1 core, 512 MB, 6 GB SSD, 550 GB at 500 Mbps) or a Lite KVM from **$12/year** is the correct first order: one billing cycle, non-critical workload, backups stored somewhere else. Pay CN2 GIA money (**$66/year** for the 512 MB Los Angeles plan) only if mainland China latency is the actual thing you're buying, not a nice-to-have.
>
> 👉 [Check current ByteVirt plans, stock and pricing](https://bytevirt.com/aff.php?aff=2324)

## What ByteVirt actually is

The corporate footprint is consistent across the site footer, the contact page and third-party archives: ByteVirt LLC, Harrisonville, Missouri, with the homepage carrying a "ByteVirt · Since 2023" badge. The domain `bytevirt.com` was registered on **17 January 2023** through Porkbun LLC and is paid up to **17 January 2030**. The site sits behind Cloudflare and runs a standard WHMCS billing panel, which is what most small hosting shops use.

The infrastructure list is longer than the company's age suggests. ByteVirt's own Looking Glass at `lg.bytevirt.com` exposes **18 nodes**: three in Hong Kong (including an HK Cable TV native broadband line), five in Tokyo (including IIJ native broadband), two in Singapore, one in Taipei, five in Los Angeles and one in Salt Lake City. All 18 publish an IPv4 test address; 16 also publish IPv6. Separately, the store lists NAT exit points in Pakistan, Nigeria, the Netherlands, Ukraine and Italy, plus a Falkenstein, Germany network.

Third-party risk assessments land in the middle, not at either extreme. VPSrate classifies ByteVirt as a **"Solo operator"** with a risk score of **25/100 (medium)** and an overall 54.3/100, split into value 36, renewal 95 and performance 57. Scam Detector's algorithm scored the site **60.7 (medium trust, "Active / Medium-Risk")** across 53 aggregated factors, though that page is dated December 2025 and is an automated reputation score rather than any kind of test. Treat both as background noise, not evidence.

## Every product line, entry SKU and starting price

ByteVirt sells roughly two families: NAT VPS on shared IPv4 with a block of forwarded ports, and regular KVM VPS with a dedicated IPv4. The KVM side is then split by routing tier, and the official store page states the order plainly for mainland China access: **China Optimized · CN2 GIA > China Optimized · Elite > China Optimized · Signature > China Optimized > Standard > Lite**.

The table below lists the entry SKU of each line. Higher tiers exist inside every line (2 GB, 4 GB, 8 GB and up), and the entry configuration is where the price advantage actually lives.

| Line / entry SKU | Specs | Transfer @ port | Price from | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| NAT-256-KVM (Istanbul) | 1 core / 256 MB / 3 GB SSD, 20 NAT ports | 500 GB @ 500 Mbps | $4.75 | Annual | [ Turkey NAT](https://bytevirt.com/aff.php?aff=2324) |
| NAT-512-KVM | 1 core / 512 MB / 6 GB SSD, 20 NAT ports | 550 GB @ 500 Mbps | **$8.80** | Annual | [ NAT-512](https://bytevirt.com/aff.php?aff=2324) |
| NAT-1024-KVM | 2 cores / 1 GB / 12 GB SSD | 750 GB @ 500 Mbps | $14.00 | Annual | [ NAT-1024](https://bytevirt.com/aff.php?aff=2324) |
| Lite KVM (HK / JP) | 1 core / 512 MB / 5–8 GB SSD | 500 GB–1.5 TB @ 500 Mbps | $12.00 | Annual | [ Lite KVM](https://bytevirt.com/aff.php?aff=2324) |
| Standard KVM (Tokyo) | 1 core / 512 MB / 8 GB NVMe RAID1 | 500 GB @ 500 Mbps | $16.88 | Annual | [ Tokyo Standard](https://bytevirt.com/aff.php?aff=2324) |
| Standard KVM (Los Angeles) | 1 core / 512 MB / 5 GB SSD | 1.5 TB @ 500 Mbps | $6.00 | Semi-annual | [ LA Standard](https://bytevirt.com/aff.php?aff=2324) |
| Premium KVM (Los Angeles) | 1 core / 512 MB / 15 GB SSD | 1 TB @ 500 Mbps | $16.88 | Semi-annual | [ LA Premium](https://bytevirt.com/aff.php?aff=2324) |
| Premium KVM (Singapore) | 1 core / 512 MB / 15 GB | 500 GB @ 500 Mbps | $15.00 | Quarterly | [ SG Premium](https://bytevirt.com/aff.php?aff=2324) |
| Elite KVM (Los Angeles) | 1 core / 512 MB / 15 GB SSD | 500 GB @ 500 Mbps | $20.00 | Semi-annual | [ LA Elite](https://bytevirt.com/aff.php?aff=2324) |
| CN2 GIA (Los Angeles) | 1 core / 512 MB / 15 GB SSD | 500 GB @ 300 Mbps | $66.00 | Annual | [ LA CN2 GIA](https://bytevirt.com/aff.php?aff=2324) |
| HK-ISP (iCable home line) | 1 core / 512 MB / 15 GB SSD | 500 GB @ 500 Mbps | $55.00 | Annual | [ HK-ISP](https://bytevirt.com/aff.php?aff=2324) |
| JP-ISP (dual-ISP residential) | 1 core / 512 MB | not published | $25.00 | Quarterly | [ JP-ISP](https://bytevirt.com/aff.php?aff=2324) |
| TW Hinet (native broadband) | 1 core / 1 GB / 30 GB SSD | 20 TB @ 300 Mbps | $30.00 | Monthly | [ TW Hinet](https://bytevirt.com/aff.php?aff=2324) |
| TW Lite | 1 core / 512 MB | not published | $11.00 | Semi-annual | [ TW Lite](https://bytevirt.com/aff.php?aff=2324) |
| KVM Turkey (Istanbul) | 1 core / 512 MB / 6 GB SSD | 750 GB @ 500 Mbps | $14.00 | Annual | [ Turkey KVM](https://bytevirt.com/aff.php?aff=2324) |

**Read the price column as a starting point, not a quote.** ByteVirt's ToS reserves the right to reprice services at the start of your next billing cycle, and stock moves: several entry SKUs show single-digit availability on the store pages. The official NAT page confirms $8.80/year for NAT-512-KVM and $14.00/year for NAT-1024-KVM; the rest of the figures above come from store listings and third-party price trackers that occasionally disagree with each other by a wide margin. Confirm the number in the cart before you pay.

## Three things you can verify yourself in ten minutes

**1. The legal entity matches the domain.** A WHOIS lookup on `bytevirt.com` returns a 2023 registration on a seven-year term, and the registrant details line up with the Missouri LLC address printed in the site footer. A throwaway reseller running on a three-month-old domain does not usually buy a seven-year registration.

**2. The refund clause is specific enough to be enforceable.** The ToS reads: *"All normal VPS services are eligible for a limited refund. The refund covers the Virtual Private Server plan itself, and does not include control panel add-on services such as cPanel or DirectAdmin."* The help centre then lists the qualifying conditions. All of these must be true:

- The request is made **within 7 days of account registration**
- It is a **new customer's first service**
- Requests made **more than 24 hours after registration** carry a **$1 processing fee**

That first bullet is the one people misread. The clock starts when the account is created, not when the invoice is paid.

**3. You can test the network before paying.** Every product page links its own Looking Glass entry, and the central LG covers the 18 nodes listed above. Ping and MTR from your own connection during your own evening peak. This is the single most useful pre-purchase step with a budget provider, and ByteVirt makes it available without a login.

Payments accepted, per the official contact FAQ: **Alipay, UnionPay (including QuickPass) and USDT on TRC20**, with PayPal also appearing on the checkout. That combination is why the brand circulates in Chinese-language hosting forums rather than English ones.

## Five limits that don't appear in the price

This is the part that gets skipped in most write-ups, and it is the part that decides whether you'll be writing an angry forum post in week three.

**NAT plans ship with an IPv4 that is blocked in mainland China.** The official product page says it outright: *"IPv4 is blocked by GFW by defaults, please use IPv6."* If you don't have IPv6 on your home or office connection, an $8.80 NAT box is not reachable from where you're sitting. This is a design decision for cheap shared-IP service, not a fault, but it disqualifies a lot of buyers who never read past the price.

**Traffic overage means a 1 Mbps port, not an invoice.** ByteVirt throttles rather than bills: *"Port speed limited to 1Mbps after traffic exceeded."* For the rest of the billing cycle you have a 1 Mbps link. On a 550 GB allowance that's a fair trade; on a plan you're using for anything throughput-sensitive, plan the headroom.

**CPU is explicitly fair share, and sustained load gets noticed.** The terms allow ByteVirt to step in when a customer pins a full core for more than about ten minutes at a stretch, or runs a sustained average load around 30% of a core. Expect a request to reduce load, and eventually a reboot if you don't.

**You cannot change datacenter after ordering.** Both the NAT and KVM product pages carry *"Location can't be changed after order placed."* Picking the wrong city means buying a second plan. Use the Looking Glass first.

**A long list of plans and situations are excluded from refunds.** Per the refund policy, there is no refund if you paid in crypto, if the order isn't your first service, on renewal invoices, on services suspended for AUP or ToS violations, once you've used **5% of the plan allowance or 20 GB** of traffic, on upgraded services, if the dedicated IPv4 was blocked after purchase, or if a gift VPS was claimed. On top of that, **NAT and promotional plans are non-refundable**, and the TW-ISP product page adds *"No refunds for this product"* in plain text. If a product page says no refunds, the product page wins.

The practical upshot: the $8.80 NAT box is a one-way ticket. There's no seven-day safety net on it. 👉 [If you want the plan that does carry the 7-day window, start with a standard KVM line](https://bytevirt.com/aff.php?aff=2324).

## What the second year actually costs

Two facts sit next to each other here and shouldn't be merged into one.

ByteVirt's ToS reserves the right to change prices at the start of a customer's next billing cycle for that service, and the store notes that pricing follows stock, applying to new orders. Meanwhile VPSrate's price history for the Los Angeles NAT LXC 512 MB records a **renewal at the same rate as the initial order**, a 0% increase, and describes that as the historical pattern for that SKU. Renewal stability is a real selling point in this segment, and ByteVirt scores **95/100 on renewal** in that same tracker.

What that means in cash, using verified entry prices:

- **NAT-512-KVM:** $8.80 in year one, $8.80 in year two if the pattern holds. Total outlay over two years under $18.
- **CN2 GIA Los Angeles 512 MB:** $66/year, roughly $5.50/month equivalent. The 1 GB tier is listed at **$12/month** on the official-checked archive, which is $144 a year if you pay monthly. Annual billing on the small tier is where the discount sits.
- **TW Hinet native:** $30/month, $360/year. This one is a residential-line product with a 20 TB allowance, and it is priced like the scarce thing it is.

The $1 processing fee on refunds requested more than 24 hours after registration is worth naming as a cost: a short trial of a standard KVM effectively costs a dollar plus whatever your payment processor charges.

## Performance: what third-party benchmarks actually show

No one has published a long-run, multi-node benchmark suite for ByteVirt, so treat these as snapshots rather than a specification.

A Geekbench 5 run recorded on 23 July 2026 on an Intel Xeon Gold 6133 at 2.50 GHz returned **486 single-core / 898 multi-core**, about 56.5% of an unverified whole-machine estimate for that chip. Disk figures from the same batch: **FIO 4K at 23.1 MB/s**, **FIO 1M at 2,856 MB/s**. That 4K number is the one to care about if you're running anything with small random reads, like a database or a busy WordPress install. It is not fast.

Latency baselines from mainland China, from the same tracker: **China Telecom 217.5 ms, China Unicom 186 ms, China Mobile 201 ms** overall. By location, Los Angeles measured **CT 170 / CU 152 / CM 162 ms**, and Istanbul **CT 265 / CU 220 / CM 240 ms**. Those are static pings, not peak-hour load tests.

On reputation, VPSrate's summary is that community sentiment is "generally positive," with users citing value for money, fast ticket handling and prompt refunds, alongside packet loss on some routes during evening peak and unstable streaming unlock (Netflix in particular). One secondhand account, attributed to a Chinese review site and explicitly unverified, describes ByteVirt issuing full refunds to every customer on a San Jose ISP launch after complaints about the IP range. There is also a documented negative: an approximately **five-hour western US outage on 6 May 2025**, with bytevirt named on a third-party list of affected providers. The affected datacenters, recovery timeline and any compensation were never confirmed publicly.

Note the support model before you benchmark anything: the ToS states *"As our services are unmanaged, ByteVirt provides hardware support related to customers server functioning."* Hardware only. No software support beyond what you selected at order time, and no published response-time commitment. Tickets and a Telegram channel are the channels. A status page runs at `kk.bytevirt.net` on Uptime Kuma, grouping monitors by region.

## Who should not buy from ByteVirt

Be honest with yourself on these five, because each one turns a cheap plan into an expensive lesson.

**You need an SLA or a credit-backed uptime guarantee.** ByteVirt publishes neither. The status page is informational. If your revenue depends on the box being up, a five-hour regional outage like the May 2025 one is a business event, and there's no contract to point at afterward.

**You want managed hosting.** Unmanaged means unmanaged. Nobody is going to debug your nginx config, and the ToS says as much.

**You're compiling, transcoding or running inference.** Fair-share CPU plus a 486 single-core Geekbench score rules this out. A sustained full-core workload is exactly the pattern the terms describe as grounds for intervention.

**You don't have IPv6 and you want the $8.80 NAT plan.** The IPv4 is blocked by default for mainland access. Without IPv6 you have an unreachable server and no refund path.

**You need to move regions later.** Datacenter changes aren't offered after ordering. If you're not sure between Tokyo and Los Angeles, buy one, test it with the Looking Glass first, and accept that a wrong guess is a new order.

If none of those apply, the trade is straightforward: you're accepting operator risk and no SLA in exchange for prices that are roughly an order of magnitude below the established premium China-optimized providers. The same budget bracket includes names like HostDare and a handful of other small shops, and the premium tier is occupied by DMIT and BandwagonHost at several times these prices. ByteVirt sits in the cheap end of that spectrum deliberately.

## FAQ

**Is ByteVirt a scam?**
No evidence points that way. It's a registered Missouri LLC trading since 2023, with a seven-year domain registration, a published ToS with a functioning refund clause, 18 public Looking Glass nodes and a payment stack that includes Alipay and UnionPay. Independent trackers describe it as a solo operation with medium risk rather than a fraud site. The realistic risk isn't fraud, it's operational: one person, no SLA, and a small company that could change direction.

**Does ByteVirt refund?**
Yes, narrowly. Within **7 days of account registration**, on a **new customer's first service**, minus a **$1 fee** if you request more than 24 hours after registering. No refund once you've used 5% of the allowance or 20 GB, on renewals, on upgrades, on crypto payments, or if the IPv4 was blocked after purchase. NAT and promotional plans are excluded entirely, and TW-ISP says no refunds on the product page.

**Is ByteVirt good for China?**
It's competent for the price, and the tiering is honest about what you get. The official ordering is CN2 GIA > Elite > Signature > China Optimized > Standard > Lite for mainland access, and only the CN2 GIA line is explicitly labelled as CN2 GIA on the product page. Expect 150–220 ms static latency from mainland China to the US west coast and packet loss on some routes at evening peak. Test with the Looking Glass before you commit, because that's what it's there for.

**Can I change the datacenter after ordering?**
No. Both NAT and KVM product pages state that location cannot be changed after the order is placed. Choose with the Looking Glass, not with hope.

## How to decide

Three rules, based on what you're actually doing:

- **You want a cheap box for a tunnel, a monitor, a small static site or a backup target, and you have IPv6** → NAT-512-KVM at $8.80/year, or Lite KVM from $12/year if you need a real IPv4. Assume no refund and keep your own backups.
- **Mainland China access is the product you're buying** → CN2 GIA Los Angeles at $66/year for 512 MB. Run an MTR against the CN2 GIA Looking Glass node during your evening peak first; if the numbers don't beat what you already have, the upgrade isn't worth it.
- **You need a residential or ISP IP for a specific region** → HK-ISP, JP-ISP or TW Hinet, and read the port restrictions before ordering. HK-ISP may have 80, 443 and 3389 blocked, and none of these three carry a refund.

Last check before you pay: confirm the price in the cart (stock-based pricing moves), confirm you're on the right location, and confirm which refund rules apply to that specific SKU, because the product page overrides the general policy.

👉 [Start with the entry plan and one billing cycle](https://bytevirt.com/aff.php?aff=2324)
