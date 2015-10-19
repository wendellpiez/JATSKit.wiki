Welcome to the oXygenJATSframework wiki --

To do:
- [ ] See JATSKit [[ToDoList]]
- [ ] Update this page for JATSKit

### (Old content still mostly correct) ###

* What's the JATS framework for oXygen
* How to install it
* What's in it
* How to extend it
* Feature requests / developers' discussion 

For all matters related to JATS:
* JATS home page at http://jats.nlm.nih.gov/
* JATS Wiki at http://webservices.itcs.umich.edu/mediawiki/jats/index.php/Main_Page
* JATS-List at http://www.mulberrytech.com/lists/jats-list

For oXygen XML editor:
* Home page at http://oxygenxml.com
* Support forum at http://oxygenxml.com/forum/
* Users discussion list at http://www.oxygenxml.com/mailman/listinfo/oxygen-user/
 
## What's the JATS framework for oXygen

Licensed users of oXygen XML Editor or Author (http://oxygenxml.com) who wish to work in the JATS format
or with JATS-formatted data can take advantage of CSS stylesheets (for authoring) and XSLT transformations (for production of HTML and other outputs) bundled in a framework that recognizes these document types by their Formal Public Identifiers (FPIs).

Support for BITS 0.2, the book-description format (draft of Oct 2012), designed to be compatible with JATS, is included as a bonus.

The framework was developed and tested with oXygen 14.1.

## How to install it

Two methods are available. Which is better for you depends on you.

### File copying

Download and unzip the distribution and copy it into the `frameworks` folder of your oXygen installation. If you use this method, consider renaming the directory from 'oXygenJATSframework' to 'JATS', as this will look better in oXygen's interfaces.

### Install as oXygen framework Add-on

This is a good way to go if you wish oXygen to be able to receive updates to the JATS framework, or to restore the framework after an oXygen upgrade.

1. In oXygen **Options/Preferences/Add-ons**, add a new Site URL: `https://github.com/wendellpiez/oXygenJATSframework/raw/master/oXygenJATSframework.xml`.
2. In **Help/Manage Add-ons**, from the Install/Update tab, select the JATS add-on and click `Install`

## How it works

Once the framework is available in oXygen, oXygen will recognize as JATS any document whose DOCTYPE declaration includes an FPI (Formal Public Identifier) starting with the string "-//NLM//DTD". Given this binding, oXygen will

* Provide CSS stylesheets for two views, "Clean" and "Labelled", in the Author view.
* Provide a transformation scenario for a preview conversion into HTML. (And you can add scenarios to call other transformations, either those provided or your own.)
* For the current versions of JATS (NISO JATS 1.0 and BITS 0.2), an optimized DTD is provided which supplies content for oXygen tooltips (content completion) when inserting elements. (This feature is not available for older versions of the NLM DTDs. Instead, your own DTD will be used in the normal way.)

The framework can be extended to provide more transformation or validation scenarios or to recognize other DTDs. The details of how this is best done will depend on the particulars of your organization and uses. Feel free to ask on JATS-List or the oXygen Users List.

## What's in it

### CSS stylesheets for editing JATS data in oXygen Author, the WYSIWYG-like, formatted "pretty" view of the editor.

### Derivative copies of the DTDs, JATS versions 1.0 in several variants
* Authoring ("Orange")
* Publishing ("Blue"), with and without OASIS tables
* Archiving ("Green"), with and without OASIS tables
* (Plus) BITS 0.2 (draft book description format), also with and without OASIS tables

### Document templates

Starting new instances of each of these is available from `File/New`:
* Article (valid to Orange)
* Article (valid to Blue with JATS tables)
* Article (valid to Green, with JATS tables)
* Book (valid to BITS 0.2 with JATS tables)

(Please note that JATS tables closely resemble HTML tables.)

### Preview stylesheets for HTML and PDF production

Prewired with a scenario for HTML preview production using the NLM/NCBI JATS Preview stylesheets (https://github.com/NCBITools/JATSPreviewStylesheets).

The entire set of Preview stylesheets is also in the distribution, for those who wish to set up and use others. In particular, if you have a capable XSL-FO formatter, you can set up oXygen to call it and generate PDF outputs from inside oXygen.

## How to extend it

oXygen has a nice video on how to set up a framework. (They even use an earlier version of JATS as their example: not bad!) Costin Sandoi explains everything at http://www.oxygenxml.com/demo/FrameworkConfiguration.html. Of course, you modify an existing framework in much the same way as you create a new one.

You can add to or replace CSS or XSLT. Or you can perform routine modifications to support your own use of JATS. For example, if you have your own stylesheets (or your own profiles for the Preview stylesheets included) you can add transformation scenarios to use them.

## Feature requests / developers' discussion

See [[Plans]] for plans.

Or write to me or to the JATS-List at www.mulberrytech.com if you have ideas or requests, or to volunteer to implement.

-- Wendell Piez (wapiez -at- wendellpiez -dot- com)