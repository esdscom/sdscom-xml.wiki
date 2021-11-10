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
* ESCOMXML:String255 was replaced by SDScom:string256
* ESCOMXML:OrderNumber allowed for negativ numbers without an obvious reason, thus was replaced by SDScom:int20
* ESCOMXML:UseDescriptorCode was replaced by SDScom:ProductCategoryCodeEnum or SDScom:ArticleCategoryCodeEnum depending on the context, wchich means that their content is now limited to useful values.

## Numerical Values

The representation of numbers was better in naming and structure in ESCom, compared to SDScom. Thus, the current implementation is based on ESCom's types.

* ESCOMXML:NumericValue used to be a double and was replaced by xs:float which seems sufficient
* ! ESCOMXML:NumericQualifier was replaced by QualifierEnum which means that the qualifier is now lowercase and allows for "ca"
* ! ESCOMXML:Unit used to be a phrase and was replaced by SDScom:Unit, which is a sequence of a mandatory enum and an optional phrase
* ! ESCOMXML:NumericValueWithUnit has the changes that NumericValue and Unit have, especially changed Unit information
* ! ESCOMXML:NumericValueWithUnitAndQualifier has all changes that NumericValue and NumericQualifier and Unit have, especially changed Unit information, lowercase qualifiers.
* ! ESCOMXML:EffectivenessValueWithQualifier uses QualifierEnum which means that the qualifier is now lowercase and allows for "ca"

## Phrases

The SDScom phrase type allowed for parameterization of phrases, different phrase catalogues, and different phrase codes (unlike phrase IDs, different phrases can share the same code). Those features needed to be maintained, while Exposure Scenario phrases must stay limited to phrases of the ESCom/eSDScom phrase catalogue.

# Resulting changes from eSDScom 5.3 to 5.4

ESCom was more consistent in naming numerical values than SDScom, thus 
* SDScom:ExactValue became SDScom:NumericValueWithQualifier 
* SDScom:ExactUnitValue became SDScom:NumericValueWithUnitAndQualifier
and NumericValue and NumericValueWithUnit (both without Qualifier) were introduced. SDScom values now would need reassessment if qualifiers or ranges really make sense, for example for pressure and temperature data in physical properties.