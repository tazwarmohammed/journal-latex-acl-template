# ACL 2027 (ARR) review formatting

The manuscript follows the official [ACL Rolling Review (ARR) formatting guidelines](https://aclrollingreview.org/cfp) and uses the unmodified official `*ACL` style files (`acl.sty` and `acl_natbib.bst`) from `acl-org/acl-style-files`.

Use A4 paper, two-column layout, 11-point main text (`\documentclass[11pt]{article}`), captions at 10 points (configured by `acl.sty`), embedded fonts, anonymous review mode (`\usepackage[review]{acl}`), anonymous authorship (`\author{Anonymous ACL submission}`), empty PDF author metadata, page numbers, and marginal line numbers. Keep table and figure contents legible; never override margins, body font sizes, or caption font sizes.

For an ACL 2027 long-paper submission via ARR, the main body (Sections 1 through Conclusion) must not exceed **8 pages** in review mode (up to 9 pages for camera-ready). Unnumbered `\section*{Limitations}` and `\section*{Ethical Considerations}` (placed after Conclusion and before References), `References`, and `\appendix` sections do not count toward the 8-page main-content limit, though reviewers are not required to read appendices so all core claims and evidence must remain self-contained in the main paper.

Rebuild and visually inspect the PDF after edits; verify page boundaries (Conclusion ending on or before page 8), anonymous metadata, captions, figures, table widths, citations, and reference resolution. See `README.md` for the manuscript's current page allocation and outstanding author checks. Legacy TACL templates and helper scripts (`tacl2021v1.sty`, `fix_*.py`, etc.) in this directory do not define ACL 2027 submission requirements.
