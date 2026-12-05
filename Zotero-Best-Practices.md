# Zotero in the Soundbendor Lab

[Zotero](https://www.zotero.org/) is a free reference manager. The lab uses a shared Zotero **group library,
"Soundbendor"**, as a searchable catalog of the lab's paper library.

**The group holds metadata only, never PDFs.** The PDFs live in one master copy on the HPC research share:
`/nfs/guille/eecs_research/soundbendor/library/`. Every paper in the library has one item in the Zotero group, and
the group is kept in sync automatically.

## Getting access
1. Install [Zotero 7](https://www.zotero.org/download/) and the Zotero Connector for your browser.
2. Make a free zotero.org account and ask Patrick to invite you to the **Soundbendor** group.
3. In Zotero, the group appears under *Group Libraries* in the left pane.

## Finding a paper and its PDF
- There is one collection per topic (e.g. *emotion*, *timbre*, *music*). Search the whole group with the search box.
- Each item's **Extra** field carries two lines:
  ```
  Citation Key: smith2020deep
  Library: emotion/smith2020deep.pdf
  ```
- The PDF is at `/nfs/guille/eecs_research/soundbendor/library/` + the `Library:` path, e.g.
  `/nfs/guille/eecs_research/soundbendor/library/emotion/smith2020deep.pdf`. Open it on the HPC (for example in VS Code
  connected over Remote-SSH) or copy it to your own machine for reading.

## Citing
- Citation keys follow `firstauthorYEARfirstword` and are the same everywhere: in Zotero (Zotero 7 and Better BibTeX
  read the `Citation Key:` line), in the `.bib` file next to each PDF, and in the combined
  `/nfs/guille/eecs_research/soundbendor/library/library.bib`.
- The library cites the published version of a paper (journal or proceedings), not the preprint, whenever one exists.
- To build a bibliography in Overleaf or LaTeX, copy entries from `library.bib` or export a collection from Zotero as
  BibTeX.

## Adding a paper
Don't add items to the group yourself. To get a paper into the library (and so into Zotero):
- **From the HPC:** `sb-request paper <DOI | arXiv ID | link | PDF | .bib>`. See
  [[Requesting Papers, Datasets and Models|Requesting-Papers-Datasets-and-Models]].
- **From Zotero:** save the item (with the Zotero Connector, or drag it in) to the group's **Inbox** collection. The
  steward files it into the library, finds the published PDF, and moves the item to its topic collection.

## Please don't
- **Attach PDFs or files to group items.** The group is metadata only (storage limits and publisher copyright);
  the PDF is already on the HPC.
- **Edit, move or delete group items or collections.** The group mirrors the library and changes can be overwritten.
  If something is wrong (title, authors, year, venue), add a note to the item or tell Patrick, and it is fixed at the source.
- Use your own **My Library** for personal reading lists, notes and project collections; it's private to you.

## Resources
- [OSU Library's Guide to Zotero](https://guides.library.oregonstate.edu/zotero)
