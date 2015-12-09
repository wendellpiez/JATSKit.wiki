- [x] Finish framing out ebook mockup / EPUB apparatus incl ToC, metadata, colophon
- [ ] Confirm the kit is ready for testing outside any oXygen project
  - [x] Migrate project transformation scenarios to framework
  - [ ] Update framework document type bindings (FPIs?)
  - [ ] Test
- [ ] Test multi-level book-part splitting
  - [ ] XSLT to produce links to nested book-parts
- [ ] Element coverage assessment
  - [ ] XProc event log pipeline
  - [ ] XSLT to emit events (filter anything noteworthy)
  - [ ] XSLT enhancements
- [ ] Update docs include XML samples
- [ ] Assemble a broad representation of sample files?
- [ ] CSS
  - [ ] One-page HTML using JATS-preview XSLT
  - [ ] Web site XHTML
  - [ ] Inside EPUB
  - [ ] Book apparatus as well as contents
- [ ] Extend JATS Preview XSLT (`bits-preview.xsl`)
  - [ ] Layer over `jats-preview.xsl` to make a single page preview of BITS
  - [ ] And - should this module be pushed upstream?
- [ ] EPUB XSLT
  - [ ] Extend to handle JATS not only BITS (map JATS into BITS with single book-part)
- [ ] EPUB book cover? SVG?
- [ ] Update DTDs (wait for JATS 1.1, BITS 2.0)
  - [ ] Update element content completion support for new DTDs (see `styleguide` directory for models)
  - [ ] confirm any sample file validity to new DTDs
- [ ] XSL-FO for BITS
- [ ] Further oXygen UI enhancements. Possibles:
  * Buttons to insert block-level elements of various kinds including lists
  * Same for (some) inline elements
  * Insert graphics and figures, with widgets for image selection
  * Support for editing tables -- JATS (HTML) tables and/or OASIS tables depending on ... DTD?
  * More Schematron / QuickFix
- [ ] More templates / schematron? E.g., JATS4R?
      

What functionalities are available in other frameworks that would be good to have?
