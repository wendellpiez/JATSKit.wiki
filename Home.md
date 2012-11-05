Welcome to the oXygenJATSframework wiki --

* What's the JATS framework for oXygen
* What's in it
* How to extend it
* Feature requests / developers' discussion 

For all matters related to JATS:
* JATS home page at http://jats.nlm.nih.gov/
* JATS Wiki at http://webservices.itcs.umich.edu/mediawiki/jats/index.php/Main_Page
* JATS-List at http://www.mulberrytech.com/lists/jats-list

## What's the JATS framework for oXygen

Licensed users of oXygen XML Editor or Author (http://oxygenxml.com) who wish to work in the JATS format
or with JATS-formatted data (conformant to the current JATS DTDs) can take advantage of CSS stylesheets (for authoring) and XSLT transformations (for production of HTML and other outputs) bundled in a framework that recognizes these document types by their Formal Public Identifiers (FPIs).

Support for BITS 0.2, the book-description format (draft of Oct 2012), designed to be compatible with JATS, is included as a bonus.


## What's in it

### CSS stylesheets for editing JATS data in oxgyen Author, the formatted "pretty" view of the editor.

### Derivative copies of the DTDs, JATS versions 1.0 in several variants
* Authoring ("Orange")
* Publishing ("Blue"), with and without OASIS tables
* Archiving ("Green"), with and without OASIS tables
* (Plus) BITS 0.2 (draft book description format)

### Document templates

Starting new instances of each of these is available from `File/New`:
*   article (valid to Orange)
*   article (valid to Blue with JATS tables)
*   article (valid to Gree, with JATS tables)
*   Book (valid to BITS 0.2)

(Please note that JATS tables closely resemble HTML tables.)

### Preview stylesheets for HTML and PDF production

Prewired with a scenario for HTML preview production using the NLM/NCBI JATS Preview stylesheets (https://github.com/NCBITools/JATSPreviewStylesheets).

## How to extend it

oXygen has a nice video on how to set up a framework, which explains everything. (They even use an earlier version of JATS as their example: not bad!) Costin Sandoi does an excellent job explaining everything at http://www.oxygenxml.com/demo/FrameworkConfiguration.html.

You can add to or replace CSS or XSLT. Or you can perform routine modifications to support your own use of JATS. For example, if you have your own stylesheets (or only your own profiles for the Preview stylesheets included) you can add transformation scenarios to use them.

You can add support for older JATS DTDs. (Only the JATS 1.0 DTD, backward-compatible with NLM 3.0, are included.)

## Feature requests / developers' discussion

Write to the JATS-List at www.mulberrytech.com if you have ideas or requests, or if you want to volunteer to implement.