================================================================================
  HARLOW & ASSOCIATES — Law Firm Website
  Archetype 09: Newspaper Editorial
  Version 2.0
================================================================================

OVERVIEW
--------
A complete, production-ready multi-page website for a fictional law firm,
built entirely in pure HTML, CSS, and vanilla JavaScript. No frameworks,
no build tools, no npm. Upload the folder as-is to any web host.

Design style: dense newspaper editorial layout with multi-column grids,
drop caps, thin rule borders, serif/sans-serif typography hierarchy, and
a refined dark ink + warm cream + burgundy accent color palette.


FILE STRUCTURE
--------------
  index.html          Home page — 3-column broadsheet layout, hero image,
                      stats, featured case, firm news, testimonials

  practice-areas.html Six practice areas with detailed descriptions,
                      sidebar with CTAs and firm recognition awards

  team.html           Founding partner feature, 6 partner cards with
                      expandable bios, 8 associate thumbnails, careers CTA

  cases.html          Filterable notable cases with verdict/settlement amounts,
                      mini-case sidebar, practice area results table

  contact.html        Full intake consultation form, department contacts,
                      office photo, step-by-step intake process guide

  style.css           Global design system — color tokens, typography, grid
                      layouts, components, buttons, cards, responsive rules

  main.js             Shared JavaScript — mobile nav toggle, ticker
                      animation, scroll reveal (opacity fade), smooth
                      scroll, stats counter animation, form validation

  README.txt          This file


HOW TO DEPLOY ON HOSTINGER
---------------------------
1. Log in to your Hostinger control panel (hPanel).
2. Go to "File Manager" (or use FTP with FileZilla).
3. Navigate to the public_html folder (or your domain's root folder).
4. Upload ALL files in this folder — keeping them flat at the root level.
   Do NOT create a subfolder unless you want the site at a subdirectory URL.
5. Make sure index.html is at the root (e.g., public_html/index.html).
6. Visit your domain. The site will be live immediately.

No server-side code is required. The site works on any static web host
including Hostinger, Netlify, GitHub Pages, Vercel, or simple file servers.


FONTS
-----
The site loads three Google Fonts families via a single @import in style.css:

  - Playfair Display  (headlines, masthead title)
  - EB Garamond       (body text, decks, pull quotes)
  - Libre Franklin    (labels, navigation, bylines, buttons)

An internet connection is required for fonts to load. For fully offline use,
download the font files from Google Fonts and update the @import in style.css
to point to local files.


IMAGES
------
All photos are served from Unsplash (images.unsplash.com) via direct CDN
URLs. They load only when the user visits the page (lazy loading enabled).

  - Courtroom interior     (hero background, cases header)
  - Law library            (practice areas header)
  - Chicago skyline        (contact header)
  - Michigan Ave office    (contact sidebar)
  - Attorney portraits     (team page — 14 individual portrait photos)
  - Legal documents        (home page center column)

IMPORTANT: Unsplash photos are free to use under the Unsplash License for
commercial and non-commercial projects. No attribution is legally required,
though it is appreciated. For a fully self-hosted production site, download
the images and host them locally to avoid depending on a third-party CDN.

To replace any photo, change the src= URL in the relevant HTML file.
Recommended dimensions per usage:
  - Page header backgrounds: 1400px wide, landscape
  - Attorney portraits (3:4 ratio): 500px wide
  - Associate thumbnails (landscape): 400px wide


COLOR PALETTE
-------------
  --ink        #0f1117   Near-black background and text (cool undertone)
  --ink-soft   #252830   Softened dark for body text
  --mid        #717585   Blue-grey for labels, metadata, bylines
  --pale       #dcdde3   Cool-grey rule lines and borders
  --cream      #f4f3ef   Warm off-white section backgrounds
  --paper      #f9f8f5   Main page background
  --accent     #9b2335   Burgundy-red for emphasis, kickers, verdicts
  --accent-2   #1b3a5c   Deep navy — second accent (ticker, hero overlays)
  --gold       #c09b3a   Gold for footer column labels, ticker badge


TYPOGRAPHY SCALE
----------------
  .headline-xl   clamp(2.4rem → 4.5rem)  Main hero headings
  .headline-lg   clamp(1.8rem → 2.8rem)  Article headlines
  .headline-md   clamp(1.3rem → 1.8rem)  Section headings
  .headline-sm   1.2rem                  Card titles
  .headline-xs   1.0rem                  Sidebar items

  Body text is set in EB Garamond at 17px / 1.65 line-height.
  All navigation, labels, and metadata use Libre Franklin.


SCREEN-SHAKE BUG FIX (v2)
--------------------------
The original scroll reveal used CSS transform: translateY() which caused
the browser to recalculate layout on scroll, producing a visible page
"shake" on some browsers (especially Chrome on Windows when the scrollbar
appeared/disappeared due to content-height changes).

Fixed in v2 by two changes:
  1. html { overflow-y: scroll } — forces a permanent scrollbar so the
     page width never changes when content overflows, eliminating the
     layout shift that caused the shake.
  2. Scroll reveal now uses opacity-only transitions (no transform) so
     no layout recalculation is triggered during the reveal animation.


CUSTOMIZATION QUICK REFERENCE
------------------------------
  Firm name:       Search for "Harlow" across all HTML files and replace.
  Phone number:    Search for "(312) 555-0100" — appears in masthead,
                   footer, and contact page.
  Email:           Search for "info@harlowassoc.com"
  Address:         Search for "321 N. Michigan"
  Colors:          Edit the :root variables at the top of style.css
  Fonts:           Edit the @import URL and --serif/--garamond/--sans
                   variables in style.css
  Attorney photos: Replace the src= URLs in team.html
  Cases/verdicts:  Edit the <article> blocks in cases.html
  Practice areas:  Edit the <article> blocks in practice-areas.html


BROWSER SUPPORT
---------------
Tested and compatible with:
  - Chrome 90+
  - Firefox 88+
  - Safari 14+
  - Edge 90+
  - Mobile Safari (iOS 14+)
  - Chrome for Android

Uses CSS Grid, CSS Custom Properties, IntersectionObserver, and modern
JavaScript (ES6+). No polyfills included — these features are supported
by all browsers released after 2019.


LEGAL DISCLAIMER NOTE
---------------------
The site includes standard attorney advertising disclaimers in the footer
and on the contact page, per common state bar requirements. Review these
with a licensed attorney before going live to ensure compliance with
your jurisdiction's Rules of Professional Conduct.


LICENSE
-------
This template was created as a custom deliverable. You may use, modify,
and deploy it for any commercial or personal purpose. You are not required
to credit the original creator.

The Unsplash photos used are licensed under the Unsplash License:
https://unsplash.com/license

Google Fonts are licensed under the SIL Open Font License and Apache 2.0.


================================================================================
  Built with pure HTML, CSS & JavaScript — no dependencies
  Ready for Hostinger, Netlify, GitHub Pages, or any static host
================================================================================
