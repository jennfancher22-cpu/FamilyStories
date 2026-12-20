# FamilyStories v1.0.0

A free, browser-based life story workspace for GEDCOM files from Family Tree Maker. No backend, no API key, no AI charges. The packaged index.html is self-contained; your personal GEDCOM is not included.

## GitHub Pages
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
