This page describes the mapping from the ESCom 2 schema to the eSDScom 5.4 schema definition.

# Structure

* While ESCOMXML/Substance is migrated into eSDScom, the administrative information in the tags before Substance is a subset of the information present in eSDScom, hence that structure is used.
* For the EU, the SDScom:Substance type has been enhanced to SDScom:SubstanceEU with exposure scenario information from ESCom/Substance.
* This is the mapping of ESCOM:Substance elements: [to be continued]

# Data Types

All types not mentioned below have been transferred from ESCom to eSDScom, except as listed below. Incompatible changes are marked with an exclamation sign (!).
* ESCOMXML:String255 was replaced by SDScom:string256
* ESCOMXML:OrderNumber allowed for negativ numbers without an obvious reason, thus was replaced by SDScom:int20
* ESCOMXML:NumericValue used to be a double and was replaced by xs:float which seems sufficient
* ! ESCOMXML:NumericQualifier was replaced by QualifierEnum which means that the qualifier is now lowercase and allows for "ca"
* ! ESCOMXML:Unit used to be a phrase and was replaced by SDScom:Unit, which is a sequence of a mandatory enum and an optional phrase
* ! ESCOMXML:NumericValueWithUnit has the changes that NumericValue and Unit have, especially changed Unit information
* ! ESCOMXML:NumericValueWithUnitAndQualifier has all changes that NumericValue and NumericQualifier and Unit have, especially changed Unit information, lowercase qualifiers.
* ! ESCOMXML:EffectivenessValueWithQualifier uses QualifierEnum which means that the qualifier is now lowercase and allows for "ca"
* ESCOMXML:UseDescriptorCode was replaced by SDScom:ProductCategoryCodeEnum or SDScom:ArticleCategoryCodeEnum depending on the context.
* [to be continued]

# Resulting changes from eSDScom 5.3 to 5.4

ESCom was more consistent in naming numerical values than SDScom, thus 
* SDScom:ExactValue became SDScom:NumericValueWithQualifier 
* SDScom:ExactUnitValue became SDScom:NumericValueWithUnitAndQualifier
and NumericValue and NumericValueWithUnit (both without Qualifier) were introduced. SDScom values now would need reassessment if qualifiers or ranges really make sense, for example for pressure and temperature data in physical properties.