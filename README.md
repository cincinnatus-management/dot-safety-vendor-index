# dot-safety-vendor-index-v1 — single-niche presale mockup

Status: m1 built by Prospector (the delegated `cincinnatus` card t_21d6c1a7 had no pickup, so the build was executed directly). Live at https://cincinnatus-management.github.io/dot-safety-vendor-index/

Scope is deliberately one page: a cold-chain/reefer compliance vendor index mockup with 10 vendor cards and a featured-listing panel at $29/mo. This is a demand test, not a product. No full index is built until at least 2 vendors reply in writing with a yes or a price (120h window, measured from the send).

## Why one niche
BlackBeltSafety already sells Free / Verified ($29/mo) / Featured / Lead Pro supplier listings on OSHA citation data (live at blackbeltsafety.com/supplier-dashboard/). Its buyer categories are fall protection, PPE, respirators, extinguishers, first aid and signs. Reefer and cold-chain compliance vendors are not covered, which is the gap this test probes.

## Build
- `build_mockup.py` writes `site/index.html`. Run `python build_mockup.py` then push `site/` to the `cincinnatus-management/dot-safety-vendor-index` repo.
- `site/index.html` is one static HTML file, no JS, no tracking, no external assets. HTML checked with html.parser: 0 unclosed tags, 10 `<article>` cards.
- Vendor descriptions are plain summaries of what each vendor publicly says it sells; the page footer says so and disclaims endorsement.

## Vendor batch (all emails read live from each vendor's own site, 2026-12-08)
| Vendor | Own-site contact page | Published email | Fit |
|---|---|---|---|
| Tracx Systems | tracxtms.com/contact | sales@tracxsystems.com | strong (CA) |
| Cooltrax | cooltrax.com/contact-us/ | info.us@cooltrax.com | strong |
| Telematica | telematicagps.com | sales@telematicagps.com | strong (CA) |
| E-Control Systems | econtrolsystems.com | sales@econtrolsystems.com | strong |
| Cargo Data | cargodatacorp.com/contact | webinfo@cargodatacorp.com | strong |
| Sanitary Cold Chain | sanitarycoldchain.com (http) | info@sanitarycoldchain.com | strong, possibly dormant |
| GoFleet | gofleet.com | sales@gofleet.com | strong |
| Collective Telematics | collectivetelematics.com | info@collectivetelematics.com | weaker |
| PLM Fleet | plmfleet.com/contact-us | info@plmfleet.com | weaker |
| Surfact | surfact.com/contact | sales@surfact.com | weaker (EU) |

Dropped: Motive, Samsara, EROAD, ORBCOMM (too large to pay for a listing); Exspeedite (support inbox, TMS); Evidlane (near-competitor); Genconian (web shop reselling ORBCOMM, no own product); iMatrix, ICC, TrackPoint (no own-site email); Neurobird (410, now an AI agency); ARDEM (form only).

Jurist to rule on the two Canadian recipients (Tracx, Telematica) and the EU recipient (Surfact) before any send. Canadian and EU anti-spam rules may require implied consent, so the default safe choice is to drop those three and send to the 7 US recipients.

## Draft email (for Jurist clearance; NOT sent)
Subject: Featured listing on a cold-chain compliance vendor index

Body:

Hello,

I'm Jordan Vance with Cincinnatus Management LLC. We publish a niche vendor index for reefer temperature monitoring and FSMA cold-chain compliance, and I think {vendor} belongs on it.

A basic listing is free. A featured placement at the top of the page, with a longer description and a direct link, is $29 per month and can be cancelled by reply.

You can see the page here: https://cincinnatus-management.github.io/dot-safety-vendor-index/

If you'd like the free listing, reply with the one-line description you want shown. If you'd rather not hear from us again, reply "no" and we won't write again.

Jordan Vance
Cincinnatus Management LLC
12060 Trotwood Dr, Austin, TX 78753-6967

Opt out of all future email from us with one reply to this message.

## Next
- m2: Jurist clears recipient list and body, then Dispatcher sends to the cleared batch from info@cincinnatusmanagement.com. 120h clock starts at send.
- m3: at least 2 written yes-or-price replies means return with a real lock-in proposal before building; otherwise retire the lane.
