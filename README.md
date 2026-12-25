# FamilyStories v1.1.0

A free, browser-based life story workspace for GEDCOM files from Family Tree Maker. No backend, no API key, no AI charges. The packaged index.html is self-contained; your personal GEDCOM is not included.

## Updating an existing FamilyStories GitHub Pages site
1. Before updating, open the existing app and select Data & backup > Download backup.
2. Unzip the new package and replace the existing index.html in the same repository and branch. Commit the change.
3. Wait for GitHub Pages deployment, then refresh the same published URL (Ctrl+F5 on Windows). Confirm v1.1.0 in the header.
4. Stories, home person and statuses use the same browser database as v1.0.0. The same site address and browser profile are required to retain local data. Restore a backup only if needed.

## GitHub Pages (new installation)
1. Unzip this package.
2. Create a new GitHub repository called FamilyStories.
3. Upload index.html (and optionally this README.md) into the root of the repository. Do not upload your GEDCOM, generated stories, or backup files to GitHub.
4. In repository Settings > Pages, choose Deploy from a branch, main, /(root), and Save.
5. Open the published GitHub Pages URL. You can also open index.html directly on your own computer, although browser storage and clipboard support can vary with file URLs.

## Quick start
Export an FTM GEDCOM with notes and citations, then import it into FamilyStories.
Search by name, dates, place, or relatives. Select the correct individual. Set yourself as Home person if you want to filter to direct ancestors. Select biography settings, generate a draft, edit, and copy to FTM person notes or download as text. Mark the status Reviewed or Entered in FTM.

The local generator uses templates; it does not use generative AI or live web research. The historical collection is limited to selected U.S. periods and Indiana statehood, with links to public reference materials. It does not claim a person witnessed or took part in historical events. The optional AI-ready prompt copies selected-person evidence, after confirmation, for use in an AI tool of your choosing.

Data is stored in IndexedDB for the current browser and origin. Save a backup before clearing browser data or changing devices/site addresses. Importing another GEDCOM retains progress and drafts matched by UID or conservative identity key (GEDCOM ID plus normalized name and birth details); unmatched records remain in backup. GEDCOM source/media coverage depends on the export. Media files themselves are not loaded. Some unusual date formats and genealogical relationships require manual review. Direct ancestor calculation excludes explicit non-biological relationships; unspecified parent links are included as recorded. The app never changes FTM directly. 

## Changes in v1.1.0
- A Home person banner provides a guided selection mode, change/open controls, and direct ancestor count.
- Direct ancestors only is a checkbox in Find a person. With no other filters it lists every direct ancestor (paginated); with a name it restricts matching results. Explicit guardian and other non-biological parent links are excluded.
- Star or unstar a person in the search results or person heading. Favorites appear in their own collapsible list, independent of filters and progress. They are retained in browser storage and backup version 2. Version 1 backups are still supported (they contain no favorites). Unmatched favorites are retained in backup when a GEDCOM identity changes.
- Research gaps tab identifies missing or qualified vital details, parents, marriage information, burial, census coverage, long location gaps, discrepant dates and uncited facts when applicable. Suggested record types, search dates/localities and repository links are based on GEDCOM evidence and local rules. Results are not live record searches and do not imply that a record exists or that an event occurred. U.S. guidance includes FamilySearch Catalog, National Archives and Library of Congress; Indiana State Archives appears when relevant.
- Download PDF exports the **current editor text**, including historical context and source citations if present, with person name, life dates, and page numbers. PDF text is selectable when the embedded font covers the story; for special characters outside this font the app uses browser-rendered page images to preserve them. This fallback is not text-selectable. If PDF generation fails, the option to print to PDF is offered. Existing TXT download and copy remain.
- All work remains local; no API key or network calls are needed to generate, save or export a story. Following a research resource link opens its website.

Font license: FONT-LICENSE.txt accompanies the embedded DejaVu Sans font.
