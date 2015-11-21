Welcome to the SDScom XML wiki!

This is currently a collection of items that have no proper place in the schema files themselves or on the [eSDScom web site](http://esdscom.eu). Most pages are not linked - see list on the right!

# When do changes become part of Version 4?

Changes must be

* either (downward) compatible with older releases of version 4,
* or fix a bug (see labels on issues)
to become part of version 4. 

Any other changes must become part of Version 5. Once development on version 4 stops or version 5 becomes the master version, any such changes must ecoome part of version 6, and so on.

# Development goals of Version 5

* Product-based approach (not document-based as V4) to support data exchange between different IT systems better. IT systems such as SAP usually maintain a product with links to n SDS flavours.
* DISCUSS: Support of mixtures in mixtures. This concept is used in the upcoming CLP article 45 notification format of EChA, and any data exchange must be able to transport the necessary info.