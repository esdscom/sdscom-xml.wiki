This page describes the mapping from the ESCom 2 schema to the eSDScom 5.4 schema definition.

# Structure

* While ESCOMXML/Substance is migrated into eSDScom, the administrative information in the tags before Substance is a subset of the information present in eSDScom, hence that structure is used.
* For the EU, the SDScom:Substance type has been enhanced to SDScom:SubstanceEU with exposure scenario information from ESCom/Substance.
* This is the mapping of ESCOM:Substance elements: [to be continued]

# Data Types

Incompatible changes are marked with an exclamation sign (!).
* ESCOMXML:UUID was transferred to SDScom:UUID
* ESCOMXML:String255 was replaced by SDScom:string256
* ESCOMXML:EmailAddress was transferred to SDScom:EmailAddress and used in SDScom:SdsSupplierInfo
* ESCOMXML:URL was transferred to SDScom:URL and used in SDScom:SdsSupplierInfo
* ESCOMXML:OrderNumber allowed for negativ numbers without an obvious reason, thus was replaced by SDScom:int20
* ESCOMXML:NumericValue used to be a double and was replaced by xs:float which seems sufficient
* ! ESCOMXML:Unit used to be a phrase and was replaced by SDScom:Unit, which is a sequence of a mandatory enum and an optional phrase
* ! ESCOMXML:NumericValueWithUnitAndQualifier (using NumericValue and Unit) was replaced by SDScom:ExactUnitValue, which (apart from the changed Unit information) means that the qualifier is now lowercase
* ESCOMXML:UseDescriptorCode was replaced by SDScom:ProductCategoryCodeEnum or SDScom:ArticleCategoryCodeEnum or depending on the context.
* [to be continued]

# Resulting changes from eSDScom 5.3 to eSDScom 5.4

* SDScom:SymbolEnum is renamed to SDScom:QualifierEnum. And in fact the field name "Symbol" should be "Qualifier too, but was retained for backwards compatibility.