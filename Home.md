This is currently a collection of items that have no proper place in the schema files themselves or on the [eSDScom web site](http://esdscom.eu). Subpages are not linked - see list on the right!

## Posting issues

Everybody is invited to benefit from and participate in SDScom. Really everybody, no matter if you have a chemical, technical of other background - just post your issue. While this is part of SDScom being "open", the project steering groups encourages you to **talk to some specialists before posting** in case you feel something is wrong or missing but are not sure why. These project pages and issues are maintained by active contributors in their spare time and cannot be used to replace REACH or CLP training. If they reject a request, they do not mean to be impolite but may not find enough time to explain scientific or regulatory reasons in full detail in every case.

## General design rules

From issue #185: If there are users and applications for the data, it should be included as optional fields. SDScom will not restrict the XML document to the bare necessities of law, but provide a structured approach for submission of as much safety related data as possible.

## Development goals of Version 5

All current releases of SDScom belong to version 4 and follow the paradigm that one set of data (within the tag "Datasheet") represents one Safety Data Sheet. Version 5 has no deadline yet, and even delevopment has not yet started, but it is foreseen to change this paradigm:

* It should use a product-based approach (not document-based as V4) to support data exchange between different IT systems better. IT systems such as SAP usually maintain a product with links to n SDS flavours,or in other words, all info that is the same for all national versions of an SDS is represented only once.
* DISCUSS: It may support mixtures in mixtures. This concept is used in harmonised CLP article 45 notification format of EChA, and any data exchange must be able to transport the necessary info.

More changes may be defined before development starts.
