# BuyVM in stock: what's orderable right now, which tiers sell out first, and how to catch a restock (price table inside)

As of the stock checks run on 14 November 2026, both BuyVM tiers I could verify are marked **Sold out**: Switzerland RYZEN KVM 2GB at **$10.00/mo** (last checked 08:12:38) and Las Vegas RYZEN KVM 20GB at **$95.00/mo** (last checked 08:14:16). Availability on this line arrives in batches and disappears quickly, so the practical question isn't whether the plans exist, but when the next batch lands and which size you should be ready to buy.

Below is what the trackers show, the full price ladder across the tiers that appear in public listings, the tiers worth waiting for, and what you can do besides refreshing the page.

> **Quick answer (14 November 2026).** The verified tiers are Sold out. Restocks are frequent, though: the CH 2GB listing has recorded 15 Sold out / Restocked switches, the LV 20GB listing 5. Subscribe to the restock notifier on the product page and be ready to order within minutes of an alert.
> 👉 [See what's orderable at BuyVM right now](https://my.frantech.ca/aff.php?aff=7343)

## BuyVM plans and prices: the tiers that show up in public stock listings

| Plan (location) | vCPU | RAM | NVMe | Price | Order |
| --- | --- | --- | --- | --- | --- |
| RYZEN KVM 2GB (Switzerland) | 1 | 2 GB | 40 GB | $10.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 8GB (Las Vegas) | 2 | 8 GB | 160 GB | $38.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 12GB (Las Vegas) | 3 | 12 GB | 240 GB | $56.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 20GB (Las Vegas) | 5 | 20 GB | 400 GB | $95.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 24GB (Las Vegas) | 6 | 24 GB | 480 GB | $115.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 28GB (Las Vegas) | 7 | 28 GB | 560 GB | $130.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 32GB (Las Vegas) | 8 | 32 GB | 640 GB | $145.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 32GB (New York) | 8 | 32 GB | 640 GB | $145.00/mo | [Check](https://my.frantech.ca/aff.php?aff=7343) |

These are the configurations and prices that appear in public stock tracking for the BuyVM RYZEN KVM line. The vendor's own pricing page wasn't available for a complete inventory during this check, so treat the table as a map of the tiers people actually see, not as a guaranteed full catalogue.

Stock status, separated out because it changes faster than the prices:

- **Switzerland 2GB, $10.00/mo:** Sold out, verified 14 November 2026 at 08:12:38.
- **Las Vegas 20GB, $95.00/mo:** Sold out, verified 14 November 2026 at 08:14:16.
- **Las Vegas 12GB ($56), 24GB ($115), 28GB ($130), 32GB ($145) and New York 32GB ($145):** search summaries from 14 November list these as in stock. Those summaries weren't backed by a full page fetch, so read them as "these tiers do get released" rather than "buy this today."
- **Las Vegas 8GB, $38.00/mo:** the last status update on this listing is 16 September 2026. Two months stale, so the price and configuration are probably right and the availability is certainly not current.

## Why the stock page keeps flipping between Sold out and Restocked

The CH 2GB listing carries a timeline with 15 separate entries alternating between Sold Out and Restocked. The LV 20GB listing carries 5. That pattern tells you the size of the batch matters less than the timing: inventory is opened, sells through, closes, and opens again. Nothing on either page publishes a schedule or a cadence, and I'm not going to invent one.

A second signal comes from an independent check published on 2 November 2026: every slice configuration page opened that day said orders for it "have been suspended," while Las Vegas block storage slabs were still purchasable. Suspensions and sold-out flags are the same phenomenon seen from two angles. The slice line gets closed, then reopened.

Both product pages offer a Telegram restock notifier you can subscribe to. That is the fastest channel I could confirm; email-style alerts or a public restock calendar aren't mentioned anywhere in the listings. If you're set on a specific tier, subscribe first and treat the product page as a place to buy, not a place to browse.

## Which tier is worth waiting for

The lineup scales in a straight line: 1 vCPU per 4 GB of RAM, and 20 GB of NVMe per GB of RAM. A 20 GB plan is 5 cores and 400 GB of disk; a 32 GB plan is 8 cores and 640 GB. You're not choosing between different architectures, only between sizes of the same thing.

Prices per GB of RAM sit between roughly $4.50 and $5.00 across the range, so there's no trap tier that punishes you for going small. The 2 GB at $10 is the cheapest entry at $5.00 per GB; the 32 GB at $145 works out to about $4.53. Bigger isn't dramatically cheaper, it just scales.

A few concrete calls:

- **Testing, a small site, a VPN endpoint, a monitoring box:** the 2 GB at $10.00/mo is enough. One core and 40 GB of NVMe covers a lot of small workloads, and at that price there's little to regret.
- **Between 20 GB ($95) and 24 GB ($115):** the extra $20 buys 4 GB of RAM, one more core and 80 GB more disk. If you're already spending $95 a month, that step is the cheapest upgrade in the lineup.
- **32 GB at $145:** Las Vegas and New York cost exactly the same. Pick by where your users and your other services sit, not by price.
- **Anything above 20 GB:** these are production-sized slices. If your workload fits in 8 or 12 GB, waiting for a 32 GB restock is just a slower way to spend more money.

👉 [Check the current BuyVM price list and open spots](https://my.frantech.ca/aff.php?aff=7343)

## What else you can buy while the slices are gone

BuyVM's block storage is sold separately from the compute slices, in 256 GB steps at **$1.25/month**, up to 10 TB per slab. The catch: a slab has to attach to a KVM slice in the same facility. If slices are suspended in your location, storage alone gets you nothing usable.

Two more details from the vendor's own product pages that affect the real monthly cost:

- **Backups** are a paid add-on priced at 10% of the instance's base price, or a flat $0.50/month on the 512 MB and 1 GB instances.
- The KVM line ships with a control panel (Stallion) and a template library of 100+ operating systems and appliances, including the TurnKey Linux range.

## Before you pay: what to confirm on the order page

- **Location.** Switzerland, Las Vegas and New York all appear in listings. The same 32 GB configuration is $145 in both Las Vegas and New York. One independent write-up from 2 November 2026 also mentions Miami and flags that the Switzerland location is labelled "Roost, Luxembourg" in one part of the site and "Switzerland" in the cart, so read the location name on the order form carefully before paying.
- **Billing period.** Every listing here is monthly.
- **IPv4.** Included on all the tiers in the table.
- **Bandwidth and network routing.** The tracker pages show "Bandwidth: N/A" and "Optimized line: Standard / unclassified." The transfer allowance and port speed aren't published in the sources I checked, so confirm them on the order form rather than assuming a number.
- **Renewal price and refund terms.** I couldn't verify either from public sources. The price you see is the monthly rate; whether it holds on renewal, and what happens if you cancel, has to come from the vendor's own checkout and terms.

## FAQ

**Is BuyVM in stock right now?**
Not in the tiers I verified. Switzerland 2 GB ($10/mo) and Las Vegas 20 GB ($95/mo) both read Sold out on 14 November 2026, at 08:12 and 08:14 respectively. Other tiers have shown as available in search summaries on the same day, but those weren't confirmed against a full page.

**Which plan is easiest to get?**
There's no published pattern that says one size restocks more often than another. What the timelines do show is that the same listings cycle repeatedly, so a tier that's gone today has been restocked before. Watch the exact tier you want rather than a general "in stock" flag.

**How do I find out about a restock first?**
Both product pages link to a Telegram restock notifier you can subscribe to. That's the only alerting mechanism visible in the listings. Keep payment details ready so you can complete checkout in one pass; batches have sold through before.

**What does the price include?**
A monthly KVM slice with the listed vCPU, RAM and NVMe, plus IPv4. Backups cost extra at 10% of the instance price. Block storage is billed separately at $1.25 per 256 GB per month. Bandwidth terms and any DDoS add-on pricing aren't published in the sources I checked, so verify those at checkout.

## Picking without overthinking it

Match the size to the workload, not to the discount. Small services and testing go on the $10 two-gigabyte slice. Anything that needs a real database and some headroom starts at 12 GB ($56) and the sweet spot for a growing production box is the 20 GB ($95) or 24 GB ($115) step. The 28 GB and 32 GB tiers only make sense if you already know why you need 7 or 8 cores.

Then set yourself up for the timing problem: subscribe to the restock alert, decide the tier and location in advance, and be ready to check out the moment a batch opens.

👉 [Check availability and order a BuyVM slice](https://my.frantech.ca/aff.php?aff=7343)
