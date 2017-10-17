If two actors exchange data with SDScom, the versions they use should ideally be the same. In real life, this will not always be possible. If the exporting system uses a newer version than the importing system, but the first two parts of the version numbers match (e.g. 4.2.3 -> 4.2.0), this should cause no major issues. The other way (4.2.0 -> 4.2.3), the import will lack any data fields added between the two versions.

## Rules for implementers

If the versions differ in the second version number part (see the version number page for explanations), there will be more deviations and less data successfully exchanged. To limit such issues, implementors are generally expected to follow these simple rules:
1. You should update your implementation to the latest version of SDScom at least every two years.
2. Deploy all versions that you have implemented at least for a period of two years. During this period, usually four versions will have been published.

## Short discussion of the maintenance effort

The more versions you have adopted in your software, the better for data exchange: It will offer the user a better choice of versions to match the export/import partner requirements. Adopting every version will not increase the implementation burden too much because all changes from any version n to n+1 will also be part of n+x and thus your next update.

Supporting older versions usually means no trouble at all, except for deploying the older export/import configuration that already exists. Your software might develop further and thus the connection between data fields in your system and in the XML file might break. But in a careful implementation this just means that a data field will be empty, not that the export/import is impossible. The SDScom group does not expect you to fix all such issues for older SDScom versions, but suggest you coordinate such internal data format changes with SDScom updates to the latest version, and advise your customer that he should upgrade the SDScom version if a data lack with older version happens.

## Support

It is important to maintain a common upgrade policy. If the above does not match your needs or ideas, please contact eSDScom Alliance, e.g. via email info@esdscom.eu. It is important for us to support you properly for the best possible data exchange.