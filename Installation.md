# Installation

Updated for v1.1!

## How to install JATSKit

Two methods are available. Which is better for you depends on you.

### File copying

Download and unzip the distribution and copy it into the frameworks folder of your oXygen installation.

Or copy it to the folder of your choice and add this folder (the parent folder of the unpacked directory) to your Additional frameworks directories in oXygen (see *Options > Preferences > Document Type Association > Locations*).

### Install as oXygen framework Add-on

This is a good way to go if you wish oXygen to be able to receive updates to the JATS framework, or to restore the framework after an oXygen upgrade.

In oXygen *Options > Preferences > Add-ons*, add a new Site URL:

https://github.com/wendellpiez/oXygenJATSframework/raw/develop/oXygenJATSframework.xml.

(Or try https://github.com/wendellpiez/oXygenJATSframework/raw/master/oXygenJATSframework.xml.)

Hit **Apply**.

oXygen may offer a Warning regarding an unsigned Add-on. Unfortunately since the distribution is managed through github, it can't be signed, so please click through this warning, saying **Continue Anyway**.

Once the framework is available in oXygen, oXygen will recognize as JATS any document whose `DOCTYPE` declaration (in the document prolog) includes an FPI (Formal Public Identifier) identified with the framework. (See the page [DTD versions](../DTD-Versions) for more specific info.) While the list of associated document types is limited in the general distribution, it can easily be supplemented with bindings for your own DTD by extending the framework, as described on that page.

When a document is recognized as associated with the main JATSKit framework or one of its extensions, oXygen will make the framework's various features (including display stylesheets, transformation scenarios, inline documentation etc.) available for that document. You will be able to tell it is working since "JATSKit" menu items will appear in these various places.


