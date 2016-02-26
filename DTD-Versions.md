### Supported DTD versions have the following FPIs:

* `-//NLM//DTD JATS (Z39.96) Journal Publishing DTD with MathML3 v1.1 20151215//EN` (`1.1 Blue`)
* `-//NLM//DTD JATS (Z39.96) Journal Publishing DTD with OASIS Tables with MathML3 v1.1 20151215//EN` (1.1 Blue with both table types)
* `-//NLM//DTD JATS (Z39.96) Article Authoring DTD with MathML3 v1.1 20151215//EN` ('1.1 Orange' or 'Authoring')
* `-//NLM//DTD BITS Book Interchange DTD v2.0 20151225//EN` ('2.0 Book')
* `-//NLM//DTD BITS Book Interchange DTD with OASIS and XHTML Tables v2.0 20151225//EN` ('2.0 Book' with both table types)

There are templates to create three of these, the versions with OASIS tables (which are supported in the JATSKit stylesheets).

### Extending the JATSKit for other DTDs

To support "NLM Green" (the 'Archiving DTD'), other JATS 1.1, JATS 1.0, or older NLM variants including local variants ...

oXygen will associate the JATSKit framework with any document whose FPI matches the pattern `-//NLM//DTD*`  i.e. any 'NLM-flavored' DTD. This is a good thing, since you will get automatic bindings with stylesheets and logical processes for your documents, but it comes with a hiccup if JATSKit does not have a copy of your particular flavor of the NLM DTD. Note that should you choose to copy and modify this framework (under its terms of use), this can also be adjusted.

The symptom will be, that when a document with the characteristic FPI is opened, stylesheets and transformation scenarios will be available and will even function, albeit with gaps at the edges, while files will nonetheless throw validation errors due to the system's being unable to find the file (top-level DTD entity) to which they nominally validate.

In other words - because you get "file not found" errors when trying to validate does not mean you are dead in the water with the framework.

Such an error is remedied either of two ways: a binding is provided for the file's correct DTD (using any of several available methods); or a file is migrated into a format whose binding is already recognized (which is often just as easy and may have other benefits.)

DTDs for which this will happen include the JATS Green DTD, even the current version 1.1, not because there is anything wrong with it, but simply because no development effort has gone into supporting the extra set of elements and structures in NLM Green (Archiving) - a larger set than in the versions covered (blue, orange, BITS). Users of the Green DTD who wish to use JATSKit as a basis for developing a Green Toolkit - go for it!

In any case, adding support to JATSKit for any of these DTDs including local variants of NLM DTDs is as simple as adding an XML catalog for it (providing mappings via its identifiers to files on the system) to the framework. Create a local copy of JATSKit under the Document Types menu under **Options/Preferences**. Select your framework and hit the **Edit** button. From the panel, select the **Catalogs** tab. Edit it to add your `catalog.xml` file (or whatever it happens to be), which will tell oXygen where your DTD and components are to be found. (A copy of the DTD may be put in any convenient location including the framework, if you wish your extended framework to be portable within your organization.) This may be the catalog file distributed with the DTD, a modified version thereof, or your own catalog file.

Before binding it into the framework, test your catalog file by invoking documents with its top-level FPIs in a project with the framework turned off (to prevent collision over FPIs) to ensure that it works outside the framework.

Alternatively, attach your catalog to your oXygen project (not to the framework) and get your DTD bindings that way. Due to the 'NLM' match in even an old JATS or NLM FPI, framework stylesheets and transformation scenarios should still function. Or you can bind your documents to their DTDs the old fashioned way, with system identifiers.

Note that if you do this, you should also consider extending CSS and/or XSLT to handle elements and usages in your data that are not (and cannot be) provided in the general-use "80%". Most likely, any local project will need eventually to do this anyway, but if you are extending to cover new (old) DTDs you almost certainly fall into this category.
