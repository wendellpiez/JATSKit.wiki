# Limitations

XML content recognized by JATSKit (as distributed) will be validated in the toolkit to current "standard" JATS/BITS models, namely NISO JATS 1.1, NLM BITS 2.0.

As described in the [[DTD Versions]] page, JATSKit can be extended to include other DTDs as well, as long as you have a working DTD and a catalog. For JATSKit's own catalog, see file `lib/jatskit-catalog.xml`. Note that while using JATSKit on arbitrary document types may sometimes require some work "under the hood" to address gaps in functionality, that may be true in any case.

JATSKit will generate EPUB3 not EPUB2 or other ebook formats. Its emitted HTML may not always actually be valid XHTML either, depending on exigencies.

In general, graphic files are expected to be one of JPEG (named `*.jpg` or `*.jpeg`) or PNG (named `*.png`) or SVG (named `*.svg`). When generating EPUBs and mock ebooks, image files are consolidated into one subdirectory, and name clashes are not managed. To avoid problems, image files should all have unique names (not only addresses).

However there are also definite limits in functionality due to targeting the "easy 80%" -- precisely since systems distinguish themselves on the more difficult 20%, it seems likely to offer only diminishing returns for a toolkit for everyone to try to address very specific functional requirements in detail.

JATSKit is provided without warranty, but it is also easily extensible and customizable. See [[Contributing]].
