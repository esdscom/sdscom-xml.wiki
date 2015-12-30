Welcome to the SDScom XML wiki!

This is currently a collection of items that have no proper place in the schema files themselves or on the [eSDScom web site](http://esdscom.eu). Most pages are not linked - see list on the right!

# The SDScom version number

The SDScom version number has three or four numerical parts, separated by a dot - for example, "4.2.0" . Its parts have the following meaning:

* _first number_ (currently 4): The major release of SDScom. All versions of the same major release must be downwards compatible, i.e. documents which match a any SDScom version must validate against any newer version of the same major release. There is one important exception: Any bugs (documented as issues classified with the label "bug") can and should get fixed even if they introduce incompatibilities. Any other changes must become part of Version 5. Once development on version 4 stops or version 5 becomes the master version, any such changes must ecoome part of version 6, and so on.
* _second and third number_ (e.g. .2.0): Version number of the corresponding EuPhraC / ESCom version. Since the release schedule is synchronized, these numbers correspond to the EuPhraC version released at the same time: Version 4.2.0 matches EuPhraC version 2.0.
* _fourth number_ (if present): maintenance releases between two planned releases of SDScom, e.g. to ditribute urgent bug fixes or match a project schedule.

For example, the next version after 4.2.0 will usually be 4.2.1. If EuPhraC decides to call its next version 3.0, the version would be 4.3.0. If a maintenance release would be necessary before that, it would be 4.2.0.1. (This was discussed also in [issue #39](https://github.com/esdscom/sdscom-xml/issues/39)) Note that such maintenance release numbers are not mentioned in XmlStandardVersionEnum; see also [issue #52](https://github.com/esdscom/sdscom-xml/issues/52) but a version 4.2.0.1 should be marked as 4.2.0 in SDScom data files.

# Development goals of Version 5

* Product-based approach (not document-based as V4) to support data exchange between different IT systems better. IT systems such as SAP usually maintain a product with links to n SDS flavours.
* DISCUSS: Support of mixtures in mixtures. This concept is used in the upcoming CLP article 45 notification format of EChA, and any data exchange must be able to transport the necessary info.