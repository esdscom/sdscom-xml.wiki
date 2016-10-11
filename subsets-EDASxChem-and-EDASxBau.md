Within the project SDBtransfer (www.sdbtransfer.de), the two subsets, EDASxChem and EDASxBau, of SDScomXML were defined; whereas EDASxBau is a subset of EDASxChem. The reason for defining these subsets is to restrict the effort to those data essential for the purpose of health and safety.


---

## The following elements are discarded from the the subsets EDASxChem and EDASxBau with the SDScomXML version 4.2:##

2.1.2 DpdDsdClassification  
2.1.2.1.	DpdDsdHazardClassification  
2.1.2.1.1.	DpdDsdClassificationCategory	ClassificationCategoryEnum  
2.1.2.1.2.	DpdDsdRiskPhrase	RiskPhrase  
2.1.2.1.3.	MultiplyingFactor	  
2.1.2.1.3.1.	FactorValue	int20  
2.1.2.1.3.2.	FactorComments	Phrase  
2.1.2.2.	DpdDsdClassificationComments	Phrase  
2.1.2.3.	DpdDsdClassificationNotes	Phrase  

Classification according to substance and preparation directives: The chemical’s classification according to EU directives that will be terminated - 67/548/EEC (DSD) and 1999/45/EC (DPD). The  hazard classification in accordance with EU directives valid until 2015, including notes and remarks. 

---

2.2.2 DpdDsdHazardLabelling  
2.2.2.1.	DpdDsdHazardSymbol	HazardSymbolCodeEnum  
2.2.2.2.	DpdDsdRiskPhrase	RiskPhrase  
2.2.2.3.	DpdDsdSafetyPhrase	SafetyPhrase  
2.2.2.4.	DpdDsdOtherLabellingInformation	Phrase  
2.2.2.5.	DpdDsdStandardPhrasesForSpecialRisks	Phrase  
2.2.2.6.	DpdDsdStandardPhrasesForSafetyPrecautions	Phrase  
2.2.2.7.	DpdDsdLabellingComments	Phrase  

Hazard labelling: Labelling information according to EC directives 67/548/EEC and 1999/45/EC (DSD and DPD).

---

## The following elements are new in EDASxBau 4.2.0:##

2.2.1.6 **ClpSpecialSupplementalLabelInfoMixtures**

Special supplemental labelling information: Labelling requirements according to REACH Annex XVII.

The elements for EUH is already part of EDASxChem and are also required for EDASxBau.

---

## The following elements are new in EDASxChem 4.2.0:##


3.2.1.4.2.	**IsHazardousComponent**	xs:boolean	0:1  
There is a need for an element to state if a component shall be displayed in section 3, but users have different policies on this – some want to display hazardous as well as non-hazardous components. The default value of this element should be “true”.  

New in EDASxChem 4.2.0 (https://github.com/esdscom/sdscom-xml/issues/34).  

---

In Section: 9.1.  Information on basic physical and chemical properties  
9.1.2.	**StateUnderStandardConditions**	Phrase	0:n

New in EDASxChem 4.2.0 (https://github.com/esdscom/sdscom-xml/issues/35).   

---

In Section: 14.7.  Transport in bulk according to Annex II of MARPOL 73/78 and the IBC Code:  
14.9.3.2.	**AdrTunnelRestrictionCode**	Phrase	0:n

New in EDASxChem 4.2.0 (https://github.com/esdscom/sdscom-xml/issues/36). 

