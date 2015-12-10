# Limitations

JATSKit will generate EPUB3 not EPUB2 or other ebook formats.

Graphic files need to be one of JPEG (named `*.jpg` or `*.jpeg`) or PNG (named `*.png`) or SVG (named `*.svg`). When generating EPUBs and mock ebooks, image files are consolidated into one subdirectory, and name clashes are not managed. To avoid problems, image files should all have unique names (not only addresses).

Content will be validated in the toolkit to current "standard" JATS/BITS models, namely these: JATS 1.1 (draft at time of writing), BITS 2.0 (1.0 at time of writing).

The system will do its best with other varieties of NLM JATS, but note that you will see validation errors even on documents that are "nominally valid" (even against their stipulated DTD, not the DTD being used), when they are not also valid to the DTD versions supported in JATSKit. In other words, when oXygen says "invalid", it means "invalid to the DTD I am using".

Of course, JATSKit can be extended to support any other DTDs (in particular pay attention to file `lib/jatskit-catalog.xml` for delegation via FPIs to different DTDs).

However there are also definite limits in functionality due to targeting the "easy 80%" -- precisely since systems distinguish themselves on the more difficult 20%, it seems likely to offer only diminishing returns for a toolkit for everyone to try to address specific functional requirements in detail.

JATSKit is provided without warranty, but it is also easily extensible and customizable.
