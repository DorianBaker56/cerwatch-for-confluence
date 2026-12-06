# CERwatch for Confluence: privacy notice

Last updated: 6 December 2026

CERwatch for Confluence is an app for Confluence Cloud. It checks the sources (DOIs) cited on a Confluence page against Crossref and shows whether any have been retracted, corrected or flagged. It is a checking aid, not regulatory or legal advice: you decide what to do with its results.

This notice covers the app only. Atlassian's own privacy policy covers Confluence and Rovo.

Contact: hello@cerwatch.com

## What the app reads

When you check a page, the app reads that page through Confluence as you, so it can only read pages you can read. It looks through the page text in memory for references, DOIs and the sentences that cite them. It does not keep a copy of the page.

## What the app sends outside Atlassian

The app itself sends only DOIs, and only to Crossref's public API (`api.crossref.org`). It is not allowed to contact any other server.

- A page check looks up the DOIs cited on the page (at most 60 per check), plus a small fixed set of test DOIs that confirm Crossref is answering correctly.
- The "check DOI status" action looks up a DOI that a person, or an AI tool they use, asks about.
- The "run instrument check" action looks up the same fixed test DOIs.

Each request holds the DOI, the app's name and, when one is set, CERwatch's own contact address, which Crossref asks API users to include. The app does not send page text, user names, account IDs or your site's address to Crossref. Crossref's answers are used during that check and then dropped; the app does not store them. Crossref's own terms apply to its API.

## Answers through Rovo and AI tools

When you ask CERwatch something through Rovo, or through an AI tool connected to Atlassian's MCP server, its answer includes page content: the page title, section names, the sentences that cite each source, source details and DOIs, the reference entry of any DOI that may not match, and the state and times of claim links. Rovo is part of Atlassian, so a Rovo answer stays with Atlassian. An answer through Atlassian's MCP server goes to the AI tool you connected, under that tool's own terms.

## What the app stores

The app keeps its data in Forge hosted storage, which Atlassian runs. Atlassian keeps this storage in the same location as your Confluence site.

**Claim links.** When you confirm that a sentence on a page is backed by one of its sources, the app stores:

- your Atlassian account ID;
- the page ID and page version;
- the section name and the sentence (with formatting removed; a long sentence is kept as an excerpt around the citation);
- the reference number and DOI;
- when you confirmed it.

Only the person who confirmed a link can withdraw it. A withdrawn link stays on record and stays visible, marked as withdrawn, with the time it was withdrawn.

**A weekly bookmark.** If the weekly closed-account check (below) stops part way, or some accounts could not be reported or cleared, the app keeps one Atlassian account ID as a bookmark so the next run starts from there.

The app stores nothing else: no page copies, no user names, no email addresses. Sentences and section names keep whatever was written in them, such as the names of a study's authors.

## Who can see it

- **On the page.** The "Evidence check" item at the top of a page opens CERwatch's results. Anyone who can view the page can open it and see its claim links, including withdrawn ones, and the name of the person who confirmed each one. To show those names, the page view receives the confirmers' account IDs from the app, and Atlassian shows each name; the app does not store names.
- **In Rovo and AI tool answers.** CERwatch describes who confirmed a link only as "you", "another person" or "an account that has since been closed".
- CERwatch does not copy, sell or share this data, except in the answers you ask for through Rovo or an AI tool.

## How long it is kept, and how it is removed

- Claim links, including withdrawn ones, stay until the app is uninstalled. The app has no setting that deletes them sooner.
- **Closed accounts.** Once a week the app asks Atlassian's personal data reporting service which of the account IDs it holds belong to closed accounts. For each closed account it removes the account ID from that account's claim links, withdrawn ones included. The sentence, page and DOI stay, shown as confirmed by an account that has since been closed. If a run is cut short, a later run carries on.
- **Uninstalling.** When a site admin uninstalls the app, Atlassian soft-deletes its stored data and keeps it for a set period before removing it, as described in [Forge hosted storage data lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).
- For other questions or requests, email hello@cerwatch.com.

## Logs

The app writes short error and summary lines to Atlassian's Forge logs. An error line can include a page ID and the text of the error. The app does not deliberately log page text, DOIs or account IDs.

## Changes

If the app's handling of data changes, this notice will be updated and the date above changed. Earlier versions are in this repository's history.
