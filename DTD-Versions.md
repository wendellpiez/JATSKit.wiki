### Supported DTD versions have the following FPIs:

* `-//NLM//DTD JATS (Z39.96) Journal Publishing DTD v1.1 20151215//EN` ('1.1 Blue')
* `-//NLM//DTD JATS (Z39.96) Article Authoring DTD v1.1 20151215//EN` ('1.1 Orange' or 'Authoring')
* `-//NLM//DTD BITS Book Interchange DTD v2.0 20151225//EN` ('2.0 Book')

There are templates to create each of these.

### Extending the JATSKit to support "NLM Green" (the 'Archiving DTD'), JATS 1.0, or older NLM DTD versions

oXygen will associate the JATSKit framework with any document whose FPI matches the pattern `-//NLM//DTD*`  i.e. any 'NLM-flavored' DTD. This is a good thing, since you will get automatic bindings with stylesheets and logical processes for your documents, but it comes with a hiccup if JATSKit does not have a copy of your particular flavor of the NLM DTD.

This includes the JATS Green DTD, even the current version 1.1, not because there is anything wrong with it, but simply because no development effort has gone into supporting the extra set of elements and structures in NLM Green (Archiving) - a larger set than in the versions covered (blue, orange, BITS).

In any case, adding support for any of these DTDs including local variants of NLM DTDs is as simple as adding an XML catalog for it (providing mappings via its identifiers to files on the system) to the framework. Create a local copy of JATSKit under the Document Types menu under *Options/Preferences*. Select your framework and hit the *Edit* button. From the panel, select the *Catalogs* tab. Edit it to add your `catalog.xml` file (or whatever it happens to be), which will tell oXygen where your DTD and components are to be found. (A copy of the DTD may be put in any convenient location including the framework, if you wish your extended framework to be portable within your organization.)

Test your catalog file by invoking documents with its top-level FPIs in a project with the framework turned off (to prevent collision over FPIs) to ensure that it works outside the framework, before binding it into the framework.

Alternatively, attach your catalog to your oXygen project and get your DTD bindings that way. Due to the 'NLM' match in even an old JATS or NLM FPI, framework stylesheets and transformation scenarios should still function. Or you can bind your documents to their DTDs the old fashioned way, with system identifiers.

Note that if you do this, you should also consider extending CSS and/or XSLT to handle elements and usages in your data that are not (and cannot be) provided in the general-use "80%". Most likely, any local project will need eventually to do this anyway, but if you are extending to cover new (old) DTDs you almost certainly fall into this category.
