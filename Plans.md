The current official release includes support for JATS v1.0 and BITS 0.2.

In the `develop` branch, a version supporting JATS 1.1 and BITS 2.0 is underway. See [[ToDoList]] for details.

At some point these documents will also be extended.

For now, a couple of notes on plans with regard to current limitations in the development branch, which need to be resolved and/or documented (a start at this appears on the page [[Limitations]]):

* EPUB3 is coming out, with EPubChecker (inside oXygen XML) as a validator for same. There may be reasons to wish to produce EPUB2 instead, or at any rate a backward-compatible EPUB3. Consider that the use case is probably mainly demonstration with a secondary use as as a platform for further development; i.e. JATSKit is not an OOTB "solution". However, if oXygen users needed EPUB2, we could provide it (subject to limitations including SVG and MathML support).

* EPUB is now being produced from BITS source. JATS is not supported through this pipeline. To support JATS-to-EPUB, a number of questions come up. For example, while a single JATS `article` might reasonably be made into a standalone EPUB, how might we contrive producing compilations of JATS articles? We already have XLink in BITS, which should facilitate this, so perhaps we only need to support XLink.

* MathML is entirely untested so of course YYMVVM (YYMV, very much).

* There are some restrictions on how things are named. Specifically, there should be no name clashes between resources such as graphics, which will all be copied in a single subdirectory. Support in web or EPUB production for procuring and managing resources other than `graphic/@img` is still missing, although the latter shows how they could be done. Currently, the EPUB3 will produce using JPEG, PNG or SVG images. The latter are not permitted in EPUB2.

Also feel free to communicate with (wapiez -at- wendellpiez -dot- com) or post to the JATS-List.
