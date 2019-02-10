This is currently a collection of items that have no proper place in the schema files themselves or on the [eSDScom web site](http://esdscom.eu). Subpages are not linked - see list on the right!

## Posting issues

Everybody is invited to benefit from and participate in SDScom. Really everybody, no matter if you have a chemical, technical of other background - just post your issue. While this is part of SDScom being "open", the project steering groups encourages you to **talk to some specialists before posting** in case you feel something is wrong or missing but are not sure why. These project pages and issues are maintained by active contributors in their spare time and cannot be used to replace REACH or CLP training. If they reject a request, they do not mean to be impolite but may not find enough time to explain scientific or regulatory reasons in full detail in every case.

## General design rules

From issue #185: If there are users and applications for the data, it should be included as optional fields. SDScom will not restrict the XML document to the bare necessities of law, but provide a structured approach for submission of as much safety related data as possible.

## Scope of Version 5

The current development branch of SDScom uses a **product-based paradigm** to support data exchange between different IT systems. ERP (Enterprise Resource Planning) systems such as SAP usually maintain a product with links to n SDS flavours, or in other words, all info that is the same for all national versions of an SDS is represented only once. So the root element, for historic reasons still named "DatasheetFeed", covers a list of "Datasheet"s, which cover all information for a specific manufacturing product for all markets, including but not limited to different sales product names, article numbers, classifications and composition lists for the safety data sheets in various markets. Please be aware that this development has started in early 2019 and is still to be continued for full coverage of relevant markets. The release notes have more info on the scope of each release. Of course, you are still free to create one "Datasheet" per SDS.

The internationalisation of SDScom has a nice **side effect for training**: All elements that bellong to a certain region are clearly marked: They are included in a "RegionXX" tag. So whenever you find a piece of data which has a parent "RegionEU" in its XPath, you know that this element is only relevant for European SDSs. Or at least specific for this region - there might be similar elements for other regions, such as with classifications.

SDScom wants to cover other applications as far as the data can be sensibly written in and retrieved from safety data sheets:

* It covers **listing information** for all known chemical inventories. So, even if you send just one safety data sheet, you can include what your customer needs to know for further exporting the product to other markets.

* For the EU, it covers parts of the **CLP notification according Article 45**. It holds most info necessary for nitification and represents it in a fashion compatible with the PCN format, but does not include a full or first stage composition (which is a business secret). So, if you mix your own products, or trade products under your own name, you have all ingredient information in place. Just add your composition, create a UFI, and notify.

The release manager for this version is Qualisys GmbH, www.qualisys.eu .

## Scope of Version 4

Version 4 covers EU safety data sheets and follows the paradigm that one set of data (within the tag "Datasheet") represents one Safety Data Sheet. The development of this version has ended and is superseded with version 5. Version 4.4.0 is a long-term support version and we be maintained until at least end of 2021. This means that it will be adjusted to any regulatory changes that surface during the maintenance period, but there will be no extensions in scope (which in most cases means: no "new fields").

The release manager for this version is eska GmbH, www.eska.eu .
