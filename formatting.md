# ACL 2027 / ARR review formatting

The manuscript targets an **ACL 2027 Long Paper** submission via **ACL Rolling Review (ARR)** using the unmodified official ACL style setup (`\usepackage[review]{acl}` and `acl_natbib.bst`).

- **Page format:** A4 paper, two-column layout, 11-point main text, 10-point captions, embedded fonts, anonymous authorship (`Anonymous ACL submission`), line numbers, and Arabic page numbers. Do not enable `[final]` or `[preprint]` for anonymous review.
- **Length & section ordering:**
  - Up to **8 pages** of main content through **Conclusion** (all main-body figures and tables must land on or before Page 8).
  - Immediately after Conclusion (before References), include the mandatory unnumbered **Limitations** section and the recommended unnumbered **Ethical Considerations** section; neither counts toward the 8-page limit, and neither may introduce new figures, tables, or experimental results.
  - **References** (unnumbered, unlimited pages) using `acl_natbib` with DOIs/URLs for all entries where available.
  - **Appendix** (lettered sections `A`, `B`, `C`, ... after References, unlimited pages) for architecture/optimization details, replication protocols, and complementary results.
- **Verification:** Rebuild cleanly with `latexmk -C acl_latex.tex && latexmk -pdf -interaction=nonstopmode -halt-on-error acl_latex.tex`, run `python3 tests/regression/run_tests.py`, and visually inspect all rendered PDF pages for page boundaries, double-blind compliance, figure/table legibility, and zero overfull/warning issues.
