# Installation

Updated for v1.1!

## How to install JATSKit

Two methods are available. Which is better for you depends on you.

### Install as oXygen framework Add-on

This is a good way to go if you wish oXygen to be able to receive updates to the JATS framework, or to restore the framework after an oXygen upgrade.

In oXygen *Help > Install New Add-ons*, into "Show Add-ons from:" type the URL

https://github.com/wendellpiez/JATSKit/raw/develop/oXygenJATSframework.xml

JATSKit should appear as an add-on. JATSKit was (most recently) tested with oXygen 17.1 but it should "degrade gracefully" to older versions of oXygen, so don't hesitate to try it. (Just be aware some features may be missing or may fail. It will not harm your oXygen or your data.)

### Old-fashioned file copying

If you don't like things to to be this automated, download and unzip the distribution and copy it into the frameworks folder of your oXygen installation. Or copy it to the folder of your choice and add this folder (the parent folder of the unpacked directory) to your Additional frameworks directories in oXygen (see *Options > Preferences > Document Type Association > Locations*).

## Running with JATSKit

Once the framework is available in oXygen, oXygen will recognize as JATS any document whose `DOCTYPE` declaration (in the document prolog) includes an FPI (Formal Public Identifier) identified with the framework. (See the page [DTD versions](../DTD-Versions) for more specific info.) While the list of associated document types is limited in the general distribution, it can easily be supplemented with bindings for your own DTD by extending the framework, as described on that page.

When a document is recognized as associated with the main JATSKit framework or one of its extensions, oXygen will make the framework's various features (including display stylesheets, transformation scenarios, inline documentation etc.) available. Other features, such as refactoring stylesheets, may be available to any document. (See the one that assigns the Blue FPI to any document in your system, for example.) In addition, you will be able to tell it is working since "JATSKit" menu items will appear in these various places.


