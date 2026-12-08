# Zotero in the Soundbendor Lab

[Zotero](https://www.zotero.org/) is a free reference manager. The lab uses a shared Zotero **group library,
"Soundbendor"**, as a browsable copy of the lab's paper library.

**The group has both the references and the PDFs.** The master copy is on the HPC research share
(`/nfs/guille/eecs_research/soundbendor/library/`); the group is synced from it. The group is **private**: members can
read, search, cite and download, but only the library adds or changes items. No VPN or SSH is needed to read. To add papers yourself with the Zotero Connector, use the **Soundbendor Inbox** group (see [Adding papers with the Connector](#adding-papers-with-the-connector-inbox)).

These PDFs are for lab members' own research use. Don't share them outside the lab or post them anywhere public.

## Getting access
1. Install [Zotero 7](https://www.zotero.org/download/) and the Zotero Connector for your browser.
2. Make a free zotero.org account and ask Patrick to invite you to the **Soundbendor** group.
3. In Zotero, the group appears under *Group Libraries* in the left pane.

## Finding and reading a paper
- There is one collection per topic (e.g. *emotion*, *timbre*, *ml*). Search the whole group with the search box.
- Open the PDF attached to the item. Zotero downloads it from zotero.org when you sync or first open it; in the
  group's sync settings you can choose to download files only as needed, which saves disk space (about 12 GB in all).
- Each item's **Extra** field also gives its key and its place on the HPC:
  ```
  Citation Key: smith2020deep
  Library: emotion/smith2020deep.pdf
  ```
- **Highlights and notes:** you can't annotate the group copy. Drag the paper into your own **My Library** first (it
  then counts against your own Zotero storage if you sync files).

## Citing
- Citation keys follow `firstauthorYEARfirstword` and are the same everywhere: in Zotero (Zotero 7 and Better BibTeX
  read the `Citation Key:` line), in the `.bib` file next to each PDF, and in the combined
  `/nfs/guille/eecs_research/soundbendor/library/library.bib`.
- The library cites the published version of a paper (journal or proceedings), not the preprint, whenever one exists.
- To build a bibliography in Overleaf or LaTeX, copy entries from `library.bib` or export a collection from Zotero as
  BibTeX.

## Adding papers with the Connector (Inbox)
*Pilot: open to the students Patrick has invited. Ask him to be added.*

The Soundbendor group is read-only, so you save new papers to a second group, **Soundbendor Inbox**, that you can add to. The library picks them up, files them, and they show up in the Soundbendor group.

1. Accept the invitation to **Soundbendor Inbox** (zotero.org, then Groups). It then appears under *Group Libraries* in Zotero.
2. Open the paper's page (journal, publisher, arXiv, a database) in your browser. If the publisher charges for the PDF, connect through OSU first (on campus, VPN, or the OSU Library proxy) so the Connector can fetch it.
3. Click the **Zotero Connector** button. In its pop-up, change the save location to **Soundbendor Inbox**, and make sure the PDF is checked. Don't save to the Soundbendor group itself (you can't) or leave it on My Library (the lab won't see it).
4. Check that the item has a PDF attached. If it doesn't, still save it: the library looks for an open-access copy from the DOI or title.
5. That's it. **Once a day** the library takes everything from the Inbox, finds the published version, fixes the reference and file name, files it under the right topic, and clears it from the Inbox. The paper then appears in the Soundbendor group (within a day or two) with its citation key in the *Extra* field.

Tips:
- Save one paper at a time, from the paper's own page, so the reference is clean.
- The Inbox is a hand-off point, not a place to keep things. Items you leave there disappear after the next daily pass. Keep personal reading lists and notes in your own **My Library**.
- Seeing nothing in the Soundbendor group after two days? Tell Patrick the paper's title.
- Don't add other people's papers you aren't allowed to share: the PDFs stay inside the lab.

## Other ways to add or fix a paper
Besides the Inbox, you can use the library's intake directly:
- `sb-request paper <DOI | arXiv ID | link | PDF | .bib>` (add `--now` if urgent), or
- drop PDFs into `library/intake/<your-ONID>/` (swept once a day).

See [[Requesting Papers, Datasets and Models|Requesting-Papers-Datasets-and-Models]]. If a title, author, year or PDF
is wrong, tell Patrick or put it in a `sb-request paper --note`; it is fixed in the library and syncs to Zotero.

Use your own **My Library** for personal reading lists, notes and project collections; it's private to you.

## Resources
- [OSU Library's Guide to Zotero](https://guides.library.oregonstate.edu/zotero)
