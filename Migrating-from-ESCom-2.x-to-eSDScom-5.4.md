This page describes the mapping from the ESCom 2 schema to the eSDScom 5.4 schema definition.

# Structure

* The ESCom exposure scenario format consists of administrative information, information which belongs to the SDS main body, and substance/exposure related information in ESCOMXML/Substance. While ESCOMXML/Substance is migrated into eSDScom, the other parts are a subset of the information present in eSDScom, hence not transferred.
* For the EU, the new SDScom:SubstanceEU type extends SDScom:Substance with LeadPrioritySubstance and ExposureScenario from ESCom.
* To improve readability, some careful refactoring of types took place. The only incompatible part however is that fields in Contributing Scenarios has changed to allow for inheritence of the new types
  * ContributingScenario
    * ContributingScenarioEnvironment
      * ContributingScenarioEnvironmentForWorkerUse
      * ContributingScenarioEnvironmentForConsumerUse
    * ContributingScenarioHH
      * ContributingScenarioWorker
      * ContributingScenarioConsumer

# Data Types

All types not mentioned below have been transferred from ESCom to eSDScom, except as listed below. Incompatible changes are marked with an exclamation sign (!).
* ESCOMXML:String255 was replaced by eSDScom:string256
* ESCOMXML:OrderNumber allowed for negativ numbers without an obvious reason, thus was replaced by eSDScom:int20
* ESCOMXML:UseDescriptorCode was replaced by eSDScom:ProductCategoryCodeEnum or eSDScom:ArticleCategoryCodeEnum depending on the context, wchich means that their content is now limited to useful values.

## Numerical Values

The representation of numbers was better in naming and structure in ESCom, compared to SDScom. Thus, the current implementation is based on ESCom's types.

* ESCOMXML:NumericValue used to be a double and was replaced by xs:float which seems sufficient
* ! ESCOMXML:NumericQualifier was replaced by eSDScom:QualifierEnum which means that the qualifier is now lowercase and allows for "ca"
* ! ESCOMXML:Unit used to be a phrase and was replaced by eSDScom:Unit, which is a sequence of a mandatory enum and an optional phrase
* ! ESCOMXML:NumericValueWithUnit has the changes that eSDScom:NumericValue and eSDScom:Unit have, especially changed Unit information
* ! ESCOMXML:NumericValueWithUnitAndQualifier has all changes that eSDScom:NumericValue and eSDScom:NumericQualifier and eSDScom:Unit have, especially changed Unit information, lowercase qualifiers.
* ! ESCOMXML:EffectivenessValueWithQualifier uses eSDScom:QualifierEnum which means that the qualifier is now lowercase and allows for "ca"

## Phrases

The SDScom phrase type allowed for parameterization of phrases, different phrase catalogues, and different phrase codes (unlike phrase IDs, different phrases can share the same code). Those features needed to be maintained, while Exposure Scenario phrases must stay limited to phrases of the ESCom/eSDScom phrase catalogue, resulting in two phrase types:

* ! eSDScom:EsdscomPhrase is a phrase with a newly introduced mandatory PhraseId field (not attribute) representing the eSDScom phrase ID. In its minimum instance, this is all information and the phrase is exactly what the former ESCom:Phrase type was - except for the lowercase "d" in "PhraseId" for naming consistency. As you might have guessed, this phrase type is ued in the exposure scenario where the ESCom standard required that phrases are taken only from the ESCom phrase catalogue. However, EsdscomPhrase is enhanced with FullText to help with multilingual data transfer, and with Newline to aid formatting. And it does not allow MergePhrase, i.e. parameterized phrases - which might change in future, but represents the ESCom phrase paradigm that phrase texts cannot have parameters.
* eSDScom:Phrase slightly enhances the SDScom:Phrase type with a multilingual FullText.

Both types are largely compatible. If you avoid MergePhrase-s and use the eSDScom phrase catalogue, you can implement them as one type. And if you come from ESCom, just change the PhraseID to a PhraseId and you are done.

# Resulting changes from eSDScom 5.3 to 5.4

ESCom was more consistent in naming numerical values than SDScom, thus 

* SDScom:Value became eSDScom:NumericRangeWithQualifier
* SDScom:UnitValue became eSDScom:NumericRangeWithUnitAndQualifier
* SDScom:ExactValue became eSDScom:NumericValueWithQualifier 
* SDScom:ExactUnitValue became eSDScom:NumericValueWithUnitAndQualifier
and NumericValue and NumericValueWithUnit (both without Qualifier) were introduced. SDScom values now would need reassessment if qualifiers or ranges really make sense, for example for pressure and temperature data in physical properties.