---
name: agentnet-autocomparison-by-glenn
description: Use when auditing Malaysia PropertyGuru AgentNet prices against lower public asking prices for the exact same property, or applying authorized same-unit price matches to existing listings.
---

# AgentNet Autocomparison by Glenn

Match the user's active Malaysia AgentNet ads to the lowest current independent public asking price for the same unit and offer. Keep private addresses, unit numbers, owner messages, and unpublished photos in the authorized workspace and browser. Use public project names and non-private descriptors in public searches. Never contact other advertisers to coordinate prices or authorize anything on behalf of an owner.

## Choose the mode

- **Apply** is used when the current user explicitly authorizes price changes or has a standing authorization scoped to their own Malaysia AgentNet account. Verify the account and the limits of that authorization before editing or using **Save & Exit**. Honor known price restrictions and any approval the browser or tool requires at action time. With no applicable authorization, use Audit.
- **Audit** applies when the user requests a read-only check, a draft, or reporting only. A request to maintain the skill alone does not start a price-match run. This skill does not schedule itself.

## 30-day inventory and public search

1. At the start of each run, anchor the date window to the Asia/Kuala_Lumpur calendar date when the user sent the run instruction. Use the interval from 30 calendar days earlier through the instruction date, inclusive. An active AgentNet ad or public comparable qualifies for comparison if a platform-confirmed **Posted/Listed** or **Reposted/Relisted** date falls within this window. Use the latest verified qualifying event. An older original post qualifies if it was reposted within the window. Boosts, edits, generic refreshes without an explicit repost, and search crawl dates do not qualify. Use date filters and visible date metadata first. Skip details when all verified posting and reposting dates are outside the window. If a detail page is the only date source, check the date first and stop there if neither event can be verified in-window.
2. Use the signed-in Malaysia AgentNet Listing Management page. Verify the account and platform selection, reconcile the date-filtered active inventory across pages, and map dual-platform IDs to one AgentNet record. After filtering, continue through public comparison, same-unit verification, any qualifying Apply edits, and reporting. Use a supported browser or official integration. If access is blocked, state the coverage of any public-only audit and follow the runtime handoff instructions.
3. Search **Mudah.my, iProperty, PropertyGuru, EdgeProp Malaysia (EdgeProperty)**, and other credible Malaysian public listing platforms as relevant. Open the actual in-window listing and record its URL, listing ID, advertiser, qualifying event type and date, exact asking amount and basis, and check time in MYT. Exclude the user's own copies and deduplicate syndicated listings. Exclude unavailable ads, redirects, search snippets alone, auctions, bait prices, estimates, ranges, starting prices, per-sqft figures, and materially different offers. An explicit asking amount marked negotiable is eligible. Sale or rent, currency, billing period, space included, furnishing, tenancy or possession, and material conditions must agree. Record unavailable source coverage. Resolve contradictory prices or status before using a candidate.

## Confirm the same unit

Compare AgentNet unit details and photos directly with each public candidate. Use a matching complete address, parcel, or unit identifier when available. If it is missing, distinctive unit-specific features that agree across photos and corroborating unit details can establish a high-confidence match without a unit number. Look for custom fixtures and their placement, renovation details, room transitions, and the exact view from the unit. Check them against the available size, layout, floor, orientation, parking, furnishing, and tenancy details. Generic developer images, shared project layouts, similar furniture, and a matching area or rent are leads. Require multiple distinctive points that fit together when inferring identity from photos. Treat unresolved material conflicts or weak evidence as review items. Record the matching clues without publishing private details or reusing competitor photos or copy.

## Apply checklist

Before editing, create a run ledger. For each qualifying ad record the AgentNet ID, qualifying posting or reposting date, offer type, current ask, target ask, source URL and ID, same-unit evidence, confirmed destinations, and any known price restriction. Serialize edits to the same record.

- Use the lowest qualifying public ask as the exact target if it is strictly below the AgentNet ask. Reopen both records immediately before saving. Recheck date, availability, unit match, offer terms, prices, account and destinations. Re-evaluate any change. If the lowest qualifying ask conflicts with a known price restriction, flag the listing for review. Avoid substituting a floor or a second-best offer.
- Use **My Listings → Edit → Price → Save & Exit** or the live equivalent for saving the existing active record. Set each qualifying record to its own verified target price. If the headline or description explicitly repeats that record's old asking price, update only that reference when unambiguous. Preserve the rest of the content, status and destinations. Use a free save path. A charge, credit use, Post/Repost, renewal, boost, or change outside the price edit is outside scope.
- Mark the edit pending before clicking save. Reopen the same listing to verify the new price and Active status, then check each intended public destination. If the save times out or the outcome is unclear, read back the listing before any retry. Stop the run on a verified account mismatch or systemic save failure.

## Report

Report to the user after every run, including runs with zero changes. List **every verified edit** with its AgentNet ID, property name, old → new ask, difference, public source link, and AgentNet and public verification status. If the editor shows the new price but a storefront still shows the old amount, report both observations. Include the date window, checked and skipped counts, and any sources or unfinished checks that limited the result. For review candidates report the public price, source link, and outstanding issue. Count an edit as changed only after AgentNet read-back.

Example: A run requested on 30 November MYT uses 31 October through 30 November. An AgentNet sale originally listed in July and reposted on 11 November is in scope. Its RM830,000 ask is above an in-window iProperty ask of RM800,000. Distinctive fixtures across multiple photos and matching unit details establish the same unit despite the missing unit number. A cheaper result with only a recent boost and no in-window posting or reposting date is outside scope. Save RM800,000 in Apply mode and report the RM30,000 reduction after read-back.

Official guide: https://myagentofferings.propertygurugroup.com/help-centre/welcome-to-agentnet/manage-your-listings/how-to-post-a-listing/
