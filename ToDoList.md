- [ ] Ready files for testing outside any oXygen project
  - [ ] Migrate project transformation scenarios to framework
  - [ ] Update framework document type bindings (FPIs?)
  - [ ] Test
- [ ] Test multi-level book-part splitting
  - [ ] XSLT to produce links to nested book-parts
- [ ] Element coverage assessment
  - [ ] XProc event log pipeline
  - [ ] XSLT to emit events (filter anything noteworthy)
  - [ ] XSLT enhancements
- [ ] Finish EPUB3 support
  - [ ] OPF, NCX files
  - [ ] Title page, colophon, etc. etc.
- [ ] Update docs include XML samples
- [ ] Assemble a broad representation of sample files?
- [ ] CSS
  - [ ] One-page HTML using JATS-preview XSLT
  - [ ] Web site XHTML
  - [ ] Inside EPUB
  - [ ] Cover book apparatus as well as contents
- [ ] Update DTDs (wait for JATS 1.1, BITS 2.0)
  - [ ] Update element content completion support for new DTDs (see `styleguide` directory for models)
  - [ ] confirm any sample file validity to new DTDs
- [ ] XSL-FO for BITS
- [ ] Further oXygen UI enhancements. Possibles:
  * Buttons to insert block-level elements of various kinds including lists
  * Same for (some) inline elements
  * Insert graphics and figures, with widgets for image selection
  * Support for editing tables -- JATS (HTML) tables and/or OASIS tables depending on ... DTD?
- [ ] Schematron? E.g., JATS4R?
    * Graphics: base names must be unique (no like-named graphics in different locations) since their locations are flattened in the EPUB; also their base names must be legal XML names (matching `\i\c*`) since they are used as IDs.
    * Support (only) `jpeg`, `jpg`, `png` and `svg` formats.
      

What functionalities are available in other frameworks that would be good to have?
