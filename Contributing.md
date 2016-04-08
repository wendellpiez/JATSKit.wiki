# Contributing to JATSKit

JATSKit has been a volunteer effort and is likely to remain so. But there are more and more features to think about (mainly because there are always new features of oXygen that can be usefully exploited), and not everything in this (nominally 1.1) release is even designed very well. If you are in a position to contribute to or sponsor more development of JATSKit, your engagement is eagerly solicited.

For example, the lead developer is not really a typographer or designer and the CSS in JATSKit is accordingly very 'workmanlike'. Someone actually competent (even talented) with design and CSS could almost certainly make significant improvements and enhancements in the look-and-feel of JATSKit in the editor.

XSL-FO is another yawning gap. Targeting the capability of FOP 2.0 (when it comes in oXygen) would be a nice-to-have, even if formatting were rudimentary. Using the current XSL-FO stylesheet, even using a commercial FO engine (AntennaHouse) things only barely come through, and more or less demand attention to the XSL. Effectively, a PDF is out of reach unless you are an XSL-FO developer.

On the HTML side (and EPUB side), as well, bridging remaining gaps in BITS support such as Q/A, indexing and ToC structures would be good. However, it is difficult to code these cold or from fake examples; we also need actual data sets to look at for these.

OOTB, MathML is validated to MathML 3.0 by default, and simply passed through. Something that actually does something with MathML should be tried e.g. on the HTML side.

Testing testing testing! Any experience from the field of what needs to be adjusted is welcome.

Schematron, QuickFixes and Refactoring XSLTs are other huge opportunities ... starting with brainstorming functional requirements ...

Finally -- feel free to fork. Feel free to make pull requests. (No promises sight unseen of course.) Please use the Issues on this wiki to note areas of concern or interest.
