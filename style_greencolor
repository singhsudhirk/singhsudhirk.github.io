
/* The two dashed lines above tell Jekyll to process this file.
   The line below loads your GitHub Pages theme first; everything
   in this file comes after it, so these rules override the theme. */

@import "{{ site.theme }}";


/* ===================================
   HEADER & TITLE
   Your name and tagline at the top of the page
   =================================== */

/* Header block: full width, centered, no side layout from the theme */
header {
  float: none !important;
  position: static !important;
  width: 100% !important;
  text-align: center !important;
  padding: 40px 0 15px 0 !important;   /* space above and below the header */
  border-bottom: none !important;
  left: auto !important;
  right: auto !important;
}

/* Your name */
header h1 {
  text-align: center !important;
  font-size: 42px !important;
  margin-bottom: 8px !important;
}

/* Line under your name (title / affiliation) */
header p {
  text-align: center !important;
  font-size: 18px !important;
  color: #666 !important;              /* medium gray */
  margin-bottom: 0 !important;
}

/* Links inside the header: green, no underline */
header a {
  color: #117a46 !important;
  text-decoration: none !important;
  text-decoration-line: none !important;
}

/* Keeps the page title centered inside the theme's container */
.container-lg h1 {
  text-align: center !important;
}


/* ===================================
   NAVIGATION
   The menu bar that sticks to the top as you scroll
   =================================== */

.simple-nav {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 0.25rem 2rem;                   /* space between items (replaces the | bars) */
  margin: 0 0 40px 0;
  padding: 12px 0 14px 0;
  border-bottom: 1px solid #e5e5e5;    /* thin light line under the menu */
  font-size: 16px;
  position: sticky;                    /* stays at the top while scrolling */
  top: 0;
  background: white;                   /* so text doesn't show through when it sticks */
  z-index: 1000;                       /* keeps the menu above page content */
}

/* Menu links */
.simple-nav a {
  color: #117a46;                      /* green */
  text-decoration: none !important;
  font-weight: 600;                    /* semi-bold */
  padding-bottom: 4px;
  border-bottom: 2px solid transparent;
  transition: border-color 0.2s, color 0.2s;
}

/* Menu links on hover: darker green + faint green line */
.simple-nav a:hover {
  color: #095c32;
  border-bottom-color: #c9dfd0;
}

/* Current page: green underline */
.simple-nav a[aria-current="page"] {
  border-bottom-color: #117a46;
}


/* ===================================
   PROFILE IMAGE
   =================================== */

/* Photo sits on the left, text wraps around it on the right */
.profile-img {
  float: left;
  width: 230px;
  margin: 0px 30px 15px 0px;           /* top, right, bottom, left */
  border-radius: 6px;                  /* slightly rounded corners */
}


/* ===================================
   LINKS
   Default style for every link on the site
   =================================== */

section a,
a {
  color: #117a46 !important;           /* green */
  text-decoration: none;
  transition: color 0.2s;
}

section a:hover,
a:hover {
  color: #095c32 !important;           /* darker green on hover */
  text-decoration: underline;
}


/* ===================================
   PAPER STATUS
   Status line under working papers and work in progress
   (submitted, Updated September 2026, draft coming soon, etc.)
   =================================== */

.paper-status {
  font-size: 0.88rem;                  /* same size as co-authors and journal line */
  color: #8a8a80 !important;           /* light gray; #999 = lighter, #666 = darker */
  font-style: normal !important;       /* upright; change to italic if you prefer */
  margin-top: 0.15rem;                 /* small gap above */
}

/* Any link inside a status line stays gray, not green */
.paper-status a {
  color: #666 !important;
  font-style: italic;
}


/* ===================================
   PAPER STYLING (older classes)
   Not used in your current research page HTML
   =================================== */

.paper {
  margin-bottom: 25px;
}

.paper-title {
  font-weight: 400;
  color: #222;
  line-height: 1.4;
}

.paper-authors {
  color: #666;
  font-size: 15px;
  margin-top: 3px;
}


/* ===================================
   CONTENT SPACING
   Space around section headings and paragraphs
   =================================== */

/* Extra space above the first heading in a section */
section h2:first-of-type {
  margin-top: 30px;
}

/* Space above and below every section heading */
section h2 {
  margin-top: 40px;
  margin-bottom: 20px;
}

/* Space after each paragraph */
section p {
  margin-bottom: 18px;
}


/* ===================================
   FOOTER
   =================================== */

.site-footer {
  margin-top: 60px;
  padding-top: 30px;
  border-top: 1px solid #e5e5e5;       /* thin light line above the footer */
  text-align: center;
  color: #999;                         /* light gray */
  font-size: 14px;
}

.site-footer p {
  margin: 10px 0;
}


/* ===================================
   DESKTOP LAYOUT (720px and wider)
   Overrides the theme's two-column layout so the page
   is a single centered column
   =================================== */
@media print, screen and (min-width: 720px) {

  .wrapper {
    width: 100% !important;
    display: block !important;
  }

  /* Header: full width and centered (same as above, restated
     because the theme sets its own desktop header layout) */
  header {
    float: none !important;
    position: static !important;
    width: 100% !important;
    text-align: center !important;
    padding: 40px 0 15px 0 !important;
    border-bottom: none !important;
  }

  header h1 {
    font-size: 42px !important;
    margin-bottom: 8px !important;
    text-align: center !important;
  }

  header p {
    font-size: 18px !important;
    color: #666 !important;
    margin-bottom: 0 !important;
    text-align: center !important;
  }

  /* Main content column */
  section {
    float: none !important;
    width: 90% !important;
    max-width: 900px !important;         /* page width; increase for wider text */
    margin: 0 auto !important;           /* centers the column */
    padding-top: 0 !important;
  }
}


/* ===================================
   MOBILE LAYOUT (768px and narrower)
   =================================== */
@media (max-width: 768px) {

  /* Center the header on small screens */
  header {
    text-align: center !important;
  }

  header h1 {
    text-align: center !important;
    font-size: 32px !important;          /* smaller name on phones */
  }

  header p {
    text-align: center !important;
  }

  /* Photo: no longer floats; centered above the text */
  .profile-img {
    float: none !important;
    display: block;
    margin: 0 auto 15px auto !important;
    width: 85%;
    max-width: 180px;
  }
}


/* ===================================
   PAPER BUTTONS
   Boxed buttons: Abstract, Paper, Slides, STEG Working Paper, etc.
   =================================== */

.paper-meta a,
.paper-meta a:link,
.paper-meta a:visited,
.abstract-toggle {
  font-family: inherit !important;     /* same font as the page */
  font-size: 12px !important;
  font-weight: 500 !important;
  color: #117a46 !important;           /* green text */
  background: transparent !important;
  border: 1px solid #c9dfd0 !important;  /* light green border */
  border-radius: 4px !important;       /* slightly rounded corners */
  padding: 2px 9px !important;         /* space inside the box */
  line-height: 1.5 !important;
  text-decoration: none !important;
  cursor: pointer;                     /* hand cursor, also on Abstract */
  display: inline-flex !important;
  align-items: center;
  gap: 4px;                            /* space between ▶ and "Abstract" */
}

/* Buttons on hover: pale green fill, darker border and text */
.paper-meta a:hover,
.abstract-toggle:hover {
  background: #eef6f0 !important;
  border-color: #117a46 !important;
  color: #095c32 !important;
  text-decoration: none !important;
}

/* ▶ arrow on the Abstract button */
.toggle-icon {
  display: inline-block;
  transition: transform 0.2s;
  font-style: normal;
  font-size: 10px;
}

/* Arrow rotates to ▼ when the abstract is open */
.toggle-icon.open {
  transform: rotate(90deg);
}

/* "|" separator between buttons
   (color is overridden by the second .sep rule further down) */
.sep {
  color: #999;
  font-size: 13px;
}

/* Abstract box (background, padding, line height and color are
   partly overridden by the second .abstract-box rule further down) */
.abstract-box {
  margin-top: 10px;
  padding: 10px 14px;
  background: #f1f8f1;                 /* pale green background */
  border-left: 2px solid #117a46;
  font-size: 0.92em;
  line-height: 1.6;
  color: #444;
  max-width: 700px;                    /* keeps abstract lines readable */
}

/* Smooth scrolling when clicking a menu link */
html {
  scroll-behavior: smooth;
}


/* ===================================
   PAPER ENTRY
   Layout of each paper: title, co-authors, buttons, journal line
   =================================== */

/* Lets long titles wrap instead of stretching the layout */
.paper-body { min-width: 0; }

/* "with Ha Luong" line */
.paper-coauthors {
  font-size: 0.88rem;
  color: #4a4a44;                      /* dark warm gray */
  margin-top: 0.1rem;
}

/* Journal line: journal name, year, volume, pages */
.paper-journal {
  font-size: 0.88rem;
 /* color: #4a4a44;*/
  /*   color: #14532d !important;   */        /* very dark green */
  /* color:  #104527 !important; */ 
      color: #134f2b !important;            /* very dark green 5% darker*/
     /* color:  #124b29 !important;      */        /* very dark green 10% darker*/

    margin-top: 0.15rem;
}

/* Journal name only (the part inside <em>) */
.paper-journal em {
  font-style: italic !important;       /* italic journal name; change to normal for upright */
  font-weight: 500 !important;         /* slightly bolder; 400 = normal, 600 = bold */
  text-decoration: none !important;
}

/* Row that holds the buttons */
.paper-meta {
  display: flex;
  align-items: center;
  gap: 0.5rem;                         /* space between buttons */
  flex-wrap: wrap;                     /* buttons wrap to a new line on small screens */
  margin-top: 0.3rem;
  font-size: 0.82rem;
}

/* "|" separator: very light, and can't be selected when copying text
   (this color wins over the first .sep rule above) */
.sep { color: #d8d8cc; user-select: none; }

/* Abstract button extras. Font, size, display and gap here are
   overridden by the PAPER BUTTONS rule; letter-spacing and
   user-select still apply */
.abstract-toggle {
  font-family: monospace;
  font-size: 0.72rem;
  letter-spacing: 0.04em;
  cursor: pointer;
  user-select: none;
  display: inline-flex;
  align-items: center;
  gap: 0.3em;
}

/* ▶ arrow size (this size wins over the first .toggle-icon rule) */
.toggle-icon {
  font-size: 0.6rem;
  display: inline-block;
  transition: transform 0.2s;
}

/* Abstract box: hidden until "Abstract" is clicked.
   These values win over the first .abstract-box rule;
   the pale green background and max-width from that rule still apply */
.abstract-box {
  display: none;                       /* hidden by default; your script shows it */
  margin-top: 0.7rem;
  padding: 0.9rem 1rem;
  border-left: 2px solid #d8d8cc;      /* light gray line on the left */
  font-size: 0.91rem;
  line-height: 1.65;
  color: #4a4a44;
}

/* Small badge style (class "rar-badge"; not used in your current HTML) */
.rar-badge {
  font-family: monospace;
  font-size: 0.65rem;
  letter-spacing: 0.08em;
  color: #8a8a80;
  border: 1px solid #d8d8cc;
  padding: 0.1em 0.4em;
  border-radius: 2px;
  margin-left: 0.3em;
}


/* ===================================
   PAPER LISTS
   <ol class="papers"> = numbered list, <ul class="papers"> = no numbers
   (your research page uses <ul>)
   =================================== */

/* Numbered list: removes default bullets, sets up the counter */
ol.papers {
  list-style: none !important;
  counter-reset: paper-counter var(--start, 0) !important;
  padding: 0 !important;
  margin: 0 !important;
}

/* Numbered list item: number in a narrow left column, paper on the right */
ol.papers li {
  counter-increment: paper-counter !important;
  display: grid !important;
  grid-template-columns: 2rem 1fr !important;
  gap: 0 0.55rem !important;
  margin-bottom: 1.6rem !important;    /* space between papers */
  align-items: start !important;
}

/* The number itself: "1.", "2.", ... */
ol.papers li::before {
  content: counter(paper-counter) "." !important;
  font-family: monospace !important;
  font-size: 0.80rem !important;
  color: #8a8a80 !important;
  padding-top: 0.2rem !important;
  text-align: right !important;
}

/* Unordered list: no bullets, no indent */
ul.papers {
  list-style: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

/* Unordered list item. margin-bottom sets the space between papers.
   display and padding are overridden by LIST INDENT CONTROL at the bottom */
ul.papers li {
  display: grid !important;
  grid-template-columns: 2rem 1fr !important;
  gap: 0 0.55rem !important;
  margin-bottom: 1.6rem !important;
  align-items: start !important;
}

/* Bullet slot for unordered items (turned off at the bottom of this file) */
ul.papers li::before {
  content: "";                         /* no symbol */
  font-family: monospace !important;
  font-weight: 700 !important;
  font-size: 1rem !important;
  color: #8a8a80 !important;
  padding-top: 0.05rem !important;
  text-align: right !important;
}


/* ===================================
   PAPER TITLES
   =================================== */

/* All titles, linked or not: black, medium weight */
.paper-body strong,
.paper-body strong a {
  font-weight: 500 !important;         /* 400 = normal, 600 = semi-bold, 700 = bold */
  color: black !important;
}

/* Linked titles only: muted gray dotted underline to show they're clickable */
.paper-body strong a {
  text-decoration: underline dotted #aaa !important;   /* #ccc = lighter, #999 = darker */
  text-decoration-thickness: 1px !important;
  text-underline-offset: 3px;          /* gap between text and underline */
  transition: color 0.2s ease;
}

/* Linked titles on hover: turn green */
.paper-body strong a:hover {
  color: #117a46 !important;
}


/* ===================================
   PAPER BOX
   Spacing inside each paper entry
   =================================== */

ol.papers li,
ul.papers li {
  display: block;
  width: 100%;
  box-sizing: border-box;
  padding: 0.05rem 0.3rem !important;  /* for <ul>, left padding is overridden below */
  border-radius: 6px;
  background: transparent;
}


/* ===================================
   MISC
   =================================== */

/* No extra offset when jumping to the Research section */
#research {
  scroll-margin-top: 0;
}

/* Slightly tighter menu once it sticks to the top */
.simple-nav.is-sticky {
  padding-bottom: 8px;
}

/* Co-author name links: same gray as the co-author line, no green */
.paper-coauthors a,
.paper-coauthors a:hover,
.paper-coauthors a:visited,
.paper-coauthors a:active {
  color: inherit !important;
  text-decoration: none;
}


/* ===================================
   LIST INDENT CONTROL
   Final say on list layout (comes last, so it wins)
   =================================== */

ol.papers,
ul.papers {
  padding-left: 0 !important;
}

/* Unordered items: simple block, indented from the left */
ul.papers li {
  display: block !important;
  padding-left: 1.2rem !important;     /* indent of each paper; adjust here */
}

/* No bullet symbol */
ul.papers li::before {
  content: none !important;
}


/* ===================================
   POLISH (December 2026)
   Visual refinements; delete this section to go back to the previous look
   =================================== */

/* 1. Section headings ("Working Papers", ...): short green line underneath */
.markdown-body h3 {
  margin-top: 2.6rem !important;       /* 5. more space between sections */
  margin-bottom: 1.1rem !important;
}
.markdown-body h3::after {
  content: "";
  display: block;
  width: 36px;
  height: 2px;
  background: #117a46;
  border-radius: 2px;
  margin-top: 0.45rem;
}

/* 2. Space between papers (no hover highlight) */
ul.papers li {
  padding: 0.55rem 0.9rem 0.6rem 1.2rem !important;
  margin-bottom: 0.35rem !important;   /* about 1.5rem (24px) between papers */
}

/* 3. Softer photo: rounder corners and a gentle shadow */
.profile-img {
  border-radius: 10px;
  box-shadow: 0 6px 20px rgba(17, 122, 70, 0.12);
}

/* 4. Abstract box: green line on the left to match its pale green background */
.abstract-box {
  border-left: 2px solid #117a46 !important;
  border-radius: 0 6px 6px 0;
}

/* 7. Status lines a shade darker, easier to read (was #8a8a80) */
.paper-status {
  color: #666 !important;
}

/* 8. Home page: photo beside the intro text, running down to the last
      line of the contact block (no text wrapping under the photo) */
.home-hero {
  display: flex;
  gap: 30px;
  align-items: stretch;
  margin-bottom: 10px;
}
.home-hero .profile-img {
  float: none !important;
  flex: 0 0 230px;
  width: 230px;
  height: auto;
  margin: 0 !important;
  align-self: stretch;                  /* photo as tall as the text beside it */
  object-fit: cover;                    /* fills that height without stretching */
  object-position: center 20%;          /* keeps the face in frame */
}
.home-intro { flex: 1; min-width: 0; }
.home-intro > :last-child { margin-bottom: 0 !important; }

/* Phones: photo on top, centred, then the text */
@media (max-width: 768px) {
  .home-hero { flex-direction: column; align-items: center; gap: 18px; }
  .home-hero .profile-img {
    flex: none;
    align-self: center;
    object-fit: initial;
    width: 88% !important;              /* large photo on phones */
    max-width: 360px !important;
  }
  .home-intro { width: 100%; }
}

/* 9. Teaching page: course rows with a green level tag */
.course-list { margin-top: 0.5rem; }
.course {
  padding: 0.85rem 1rem;
  border-bottom: 1px solid #eef0ec;
}
.course:last-child { border-bottom: 0; }
.course-title {
  font-weight: 600;
  color: #222;
  line-height: 1.45;
}
.course-level {
  display: table;                      /* own line, under the course title */
  margin-top: 0.3rem;
  padding: 0.05rem 0.55rem;
  font-size: 0.75rem;
  font-weight: 500;
  color: #117a46;
  background: transparent;             /* white inside, like the paper buttons */
  border: 1px solid #c9dfd0;
  border-radius: 999px;
}
.course-when {
  font-size: 0.9rem;
  color: #666;
  margin-top: 0.2rem;
}
.course-note {
  margin-top: 1.75rem;
  padding: 0.85rem 1.1rem;
  background: #f1f8f1;
  border-left: 2px solid #117a46;
  border-radius: 0 6px 6px 0;
  font-size: 0.92rem;
  color: #444;
}

/* 10. No "|" between the paper buttons (the buttons are already boxed) */
.paper-meta .sep { display: none; }

/* 11. Coauthor names: very faint dotted underline, so the links are visible */
.paper-coauthors a {
  text-decoration: underline dotted #c8c8c0 !important;
  text-decoration-thickness: 1px !important;
  text-underline-offset: 3px;
}
.paper-coauthors a:hover {
  text-decoration-color: #117a46 !important;
}

/* 12. When jumping to Research, stop just below the sticky menu
       so the "Working Papers" heading isn't hidden behind it */
#research { scroll-margin-top: 70px !important; }
/* 13. Section tabs above the papers: "Working Papers (7)" etc.
       Each one jumps to its section; the numbers count themselves */
.paper-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem 1.5rem;
  margin: 2.2rem 0 1.25rem 0;          /* clear space above, so the tabs don't run into the contact links */
  font-size: 0.95rem;
}
.paper-tabs a {
  color: #117a46 !important;
  font-weight: 500;
  text-decoration: none !important;
}
.paper-tabs a:hover { text-decoration: underline !important; }
.paper-tabs-n { color: #666; font-weight: 400; font-size: 0.85em; }
/* When a tab is clicked, stop just below the sticky menu */
.markdown-body h3[id] { scroll-margin-top: 70px; }

/* 14. Your name at the top in a serif font, matching the "SKS" icon */
@font-face {
  font-family: "Source Serif 4";
  font-style: normal;
  font-weight: 600;
  font-display: swap;
  src: url("https://cdn.jsdelivr.net/npm/@fontsource/source-serif-4@5.3.2/files/source-serif-4-latin-600-normal.woff2") format("woff2");
}
header h1 {
  font-family: "Source Serif 4", Georgia, "Times New Roman", serif !important;
  font-weight: 600 !important;
  letter-spacing: 0.005em;
}

/* 15. Gold heading underlines (gold from the icon) instead of green */
.markdown-body h3::after { background: #e0b94f; }

/* 16. Menu underline in the same gold: current page, plus a faint gold on hover */
.simple-nav a:hover { border-bottom-color: #f0dfa8; }
.simple-nav a[aria-current="page"] { border-bottom-color: #e0b94f; }

/* 17. Email · Google Scholar · CV links under the contact details */
.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem 1.4rem;
  margin-top: 0.9rem !important;
}
.contact-links a {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  font-weight: 500;
  color: #4a4a44 !important;           /* dark grey text */
  text-decoration: none !important;
}
.contact-links a:hover { color: #117a46 !important; text-decoration: underline !important; }
.contact-links svg {
  width: 1.05em;
  height: 1.05em;
  fill: none;
  stroke: #117a46;                     /* green icons */
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

/* 18. Home intro: a little less space between paragraphs (was about 16px) */
.home-intro p { margin-top: 0; margin-bottom: 10px; }
