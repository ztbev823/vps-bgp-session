# VPS with BGP session: what it costs, whether your prefix will actually be announced, and why the session won't come up (BuyVM/FranTech terms, real config parameters, and the four checks that fix most failures)

A VPS with a BGP session costs between roughly $2 and $30 a month depending on the provider, and that monthly fee is the cheap half of the project. Before anyone will route your traffic you need at least a **/24 of IPv4 or a /48 of IPv6**. Smaller prefixes are not routable on the internet, and Vultr, Catalyst Host and OuiHeberg all state that floor on their own BGP pages. Address space and an ASN are the real gate.

BuyVM, the VPS brand run by FranTech, is the unusual one here: when it launched BGP sessions in 2020 it made them free, with no setup fee and no minimum term, and customers get session details by opening a ticket. What follows covers what that service includes, what a working session looks like on the wire, the four reasons a session stays stuck, and how three other providers price and gate the same feature.

> **Quick version:** if you already hold a /24 or /48 and a public ASN, BuyVM is the low-friction option, because the session itself isn't a line item on your bill. You pay for the slice and nothing else. Just confirm your target location supports sessions before you order.
> 👉 [Open the FranTech order portal for current BuyVM slice pricing](https://my.frantech.ca/aff.php?aff=7343)

## Sort out the prefix before you shop for the VPS

A BGP VPS is a machine where you run your own BGP daemon and peer with the provider's router over a real eBGP session. Your prefixes enter the global table because you announce them, not because the host assigned you an IP. That only works if the prefixes are large enough to be announced at all.

Three things have to exist first:

- **IPv4 /24 or IPv6 /48, minimum.** Anything longer gets filtered or simply isn't accepted by upstreams. Vultr's setup form requires it, Catalyst Host validates every prefix against a ROA, and OuiHeberg tells customers to contact support so they can check the setup before ordering.
- **An ASN.** Three routes exist. You register your own with your RIR. You use the provider's private ASN, which Vultr allows. Or the provider announces on your behalf and you need no ASN at all, which is how virtua.cloud's Managed BYOIP works under its own AS35661.
- **A ROA, if your provider enforces RPKI.** Requirements differ sharply. Catalyst Host rejects any prefix without a matching ROA outright rather than announcing it and letting downstreams filter it. OuiHeberg signs its own prefixes and recommends customers do the same. Vultr's documentation doesn't mention RPKI. Don't assume enforcement is universal in either direction.

The /24 is where budgets die. If you can't get one allocated, you buy or lease it, and provider-issued space is priced per IP. Catalyst sells from its own blocks at **$1 per additional IP per month**, which works out to $256/month for a full /24. That number, not the VPS fee, is usually what decides whether a project is viable. IPv6 is the cheaper path when you can get a /48.

## What BuyVM actually includes with the session

When BuyVM announced BGP sessions in July 2020 alongside ISO uploads and two-factor authentication, the terms were unusually generous for a host at that price point: sessions free, no setup fee, no minimum term, ASN approval handled through a support ticket, and manual prefixes registered against a letter of authorization. Those are launch terms from a company announcement, so treat them as the model rather than a current price list and confirm on the order page.

| What | Documented detail | What it means for you |
| --- | --- | --- |
| Session cost | Free, no setup fee, no minimum term (terms stated at launch) | Your recurring cost is the slice plus whatever your address space costs |
| Remote AS | 53667 | The ASN you peer with; your own ASN sits on the local side |
| Peer address | A published customer config for New York peers over IPv6 to `2605:6400:ffff::2` with multihop enabled | Get your own values from the ticket or panel, not from a blog |
| Getting your ASN in | Support ticket approval | Budget a day or two before launch, not an hour |
| Registering prefixes | Manual prefixes need an LOA; prefixes signed with RPKI for your ASN are imported automatically | Signing a ROA first removes most of the back-and-forth |
| Traffic engineering | Communities for blocking announcements to specific upstreams, prepending routes, null-routing IPs | You can blackhole a /32 during an attack without waiting on staff |
| Locations | Las Vegas and Luxembourg at launch; New York in production use by 2024 | Ask before assuming a newer location carries sessions |
| Slice pricing and stock | Current list on the order page | [Check current BuyVM slice pricing and availability](https://my.frantech.ca/aff.php?aff=7343) |

The RPKI detail is the one worth acting on. On a network where signed prefixes skip manual review, a ROA you publish before you order turns a support queue into an automatic import.

## What a working session looks like on the wire

Two real examples, because the parameters differ per provider and copying the wrong ones wastes an afternoon.

**Vultr** peers from a link-local address: internal AS **64515**, IPv4 neighbor **169.254.169.254**, IPv6 neighbor **2001:19f0:ffff::1**, multihop **2**, TCP MD5 required. The same neighbor addresses apply in every location. Bare Metal is different: AS **20473**, neighbor **169.254.1.1**, and Vultr doesn't send Bare Metal instances the full internet routing table.

**BuyVM** peers with AS **53667**. In a customer write-up of a New York deployment, the session runs over IPv6 to `2605:6400:ffff::2`, multihop is enabled, the next hop is set to `2605:6400:10::1`, and the config prepends AS 53667 on import as a matter of policy. Local AS in that example was the customer's own. None of this transfers between providers, and it may not transfer between BuyVM locations either.

A healthy session reads like this in `birdc show proto all <peer>`: state **Established**, a hold timer around 208/240, and an export count of at least 1. If the state is `Active` or `Connect`, nothing is being announced yet no matter what your config file says.

## Four reasons the session never comes up

Vultr's own troubleshooting list is the best short checklist for this class of problem, and three of the four items apply to any provider:

1. **You never rebooted from the control panel.** Instances deployed before BGP was enabled on the account need a reboot through the panel. Rebooting over SSH is not sufficient. This is the single most common false alarm.
2. **You're sourcing from an IP that isn't the instance's primary IP.** Only the main IP can be used for BGP. Additional IPs on the same box won't work as a session source.
3. **TCP 179 is blocked.** Check the local firewall before you check anything else.
4. **The MD5 password is wrong.** And you can't diagnose it with telnet, because the provider requires TCP MD5 authentication for the session to establish at all. Watch the traffic instead: `tcpdump -i eth0 -n net 198.51.100.0/24` shows whether packets for your block are arriving.

On BuyVM there's a fifth: approval is a ticket. If no session exists in the panel at all, you may simply still be in the queue.

👉 [Start a slice order and get the BGP ticket opened](https://my.frantech.ca/aff.php?aff=7343)

## Two BIRD details that cost people an afternoon

Most self-managed BGP VPS setups run BIRD, and two things break quietly.

**Version syntax.** From BIRD 1.5 onward, a static route to an address needs quotes: `route 198.51.100.0/24 via "203.0.113.123";`. The unquoted form from older guides fails to parse or gets rejected depending on build.

**The `protocol device` block.** Without it, static routes never appear in BIRD's table, so your export filter has nothing to export and the session looks healthy while announcing zero prefixes. Vultr's example configs include it for exactly this reason.

For per-instance addressing, a dummy interface beats a static route. Add the address with `ip addr add 198.51.100.100/32 dev dummy1`, and on the BIRD side add `protocol direct { interface "dummy*"; import none; }` between the BGP and device blocks. `birdc show route` then shows `198.51.100.100/32 dev dummy1` as a direct route, which the export filter can pick up.

One expectation to set: you won't be able to ping anything in your block until the addresses are configured inside the operating system. Traffic arriving at the interface and traffic being answered are two different milestones.

## Scaling past one box, and where anycast breaks

Announcing the same /32 from two instances gives you failover. The instance that dies stops announcing, the route withdraws, traffic moves. Vultr documents the constraints that make this work, and they're structural rather than Vultr-specific:

- You must also advertise the covering **/24 or /48**. The /32 alone won't survive.
- **All small announcements have to be in the same location.** You can't spread a /32 pair across two cities this way.
- Locations aren't linked. Using one /24 across several locations means announcing a separate /24 or /48 in each, unless you're deliberately building anycast.
- Anycast comes with no guarantee of even traffic distribution, and carrier mixes differ per location, so paths won't be equivalent.

If your plan is "one /24, several cities, same addresses everywhere," that's anycast, and you should size the decision around uneven load rather than around the session fee.

## How the alternatives compare

Prices below are as listed on each provider's page at the time of writing. Confirm them before you budget, and note that the three figures describe different products: a starting VPS price, a plan with backups and an SLA, and a per-session price are not comparable line for line.

| Provider | What you get | Price as listed | Gating |
| --- | --- | --- | --- |
| BuyVM / FranTech | Free session, no setup fee, communities for prepend and blackhole, RPKI-signed prefixes auto-imported | Slice price only | ASN approved by ticket; LOA for manual prefixes |
| Catalyst Host | Session on every vDedi plan, IPv4 and IPv6, MD5, AS-prepend 0–3, RTBH via community 65535:666 | From $29/mo, no extra session fee | Verified public ASN required; RPKI mandatory; max-prefix 100 IPv4 / 50 IPv6 per session; new routers and non-RPKI prefixes need staff review |
| OuiHeberg | Own AS208226, public looking glass, 3 Tbps DDoS on announced prefixes, FRR guide | From $2.10/mo, includes 20% French VAT | RPKI recommended, not enforced; /24 or /48 minimum |
| virtua.cloud | Sessions and BYOIP free on every VPS, redundant sessions, FRR/Quagga/BIRD examples, one-click VyOS, pfSense, MikroTik CHR; full table or default route | Free with the VPS | Self-service in minutes; Managed BYOIP under AS35661 needs no ASN of your own |

Catalyst is the strictest of the four and the most predictable because of it: no ROA, no announcement, and a 100-prefix ceiling per session that matters if you're announcing customer space. OuiHeberg's headline number is the cheapest way to get a session and DDoS filtering on announced prefixes, with the VAT caveat attached. virtua.cloud removes the ASN requirement entirely if you'd rather not run a routing daemon at all.

## Picking one

Match the provider to what you already hold.

- **ASN plus a /24 and you want the lowest recurring cost:** BuyVM. The session is free, the communities cover prepend and blackhole, and RPKI-signed prefixes skip manual registration.
- **ASN but no address space:** solve the prefix first. Provider-issued space runs about $1 per IP per month at Catalyst, and a /24 at that rate costs more than any VPS in this article.
- **No ASN and no appetite for running BIRD:** virtua.cloud's Managed BYOIP announces your space under its ASN with no configuration on your side.
- **You need enforcement, not best effort:** Catalyst, where a missing ROA is rejected at submission instead of silently filtered somewhere downstream.
- **Practising for a certification:** any of them. A session that reaches Established and exports one prefix teaches the same lesson as a production one.

Before you order, confirm two things: that the specific location you want carries BGP sessions, and that your prefix has a ROA published for your ASN. Those two answers decide whether you're live in an hour or stuck in a queue for a day.

👉 [See the current BuyVM plan list and pick a slice](https://my.frantech.ca/aff.php?aff=7343)
