Within the project SDBtransfer (www.sdbtransfer.de), the two subsets, EDASxChem and EDASxBau, of SDScomXML were defined; whereas EDASxBau is a subset of EDASxChem. The reason for defining these subsets is to restrict the effort to those data essential for the purpose of health and safety.

#Auswahl neuer Felder in EDASxChem und EDASxBau#

Mit der neuen SDScomXML-Version 4.2 muss auch das Handbuch zu EDASxChem/Bau überarbeitet werden. Dies bietet gleichzeitig eine gute Möglichkeit, die Feldauswahl der Teilmengen EDASxChem und EDASxBau an den Erfahrungen aus praktischen Umsetzung anzupassen. Die untenstehenden Felder wurden vorgeschlagen, neu mit zu den Unterformaten aufzunehmen. In den meisten Fällen betrifft dies nur EDASxChem. Generell sollte bei der Aufnahme weiterer Felder der Grundsatz berücksichtigt werden: „Soviel wie nötig, sowenig wie möglich!“ Die Teilmengen sollte auf die für den Arbeitsschutz relevanten Felder beschränkt werden, um so den Implementierungsaufwand möglichst gering zu halten. Unabhängig der definierten Teilmengen steht es natürlich jedem frei, weitere Felder des SDScomXML zu übertragen, solange die XML-Datei gegen die Schemadatei validiert.

Bitte kommentieren Sie ggf. die untenstehenden Felder, ob diese mit aufgenommen werden sollten oder ob z. B. der Implementierungsaufwand Ihrer Ansicht nach unverhältnismäßig hoch ist. Sie können gerne auch weiter Felder vorschlagen und zur Diskussion stellen. Wenn nicht zwingend erforderlich, werden nur die Felder aufgenommen und somit für das jeweilige Unterformat vorgegeben, bei denen die meisten der implentierenden Firmen einen Sinn drin sehen.

Legende:
% = entfällt; ! = Aufnahme zwingend erforderlich  

---

## Folgende Felder entfallen in EDASxChem und EDASxBau:##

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

Die Übergangsfrist für die alte Einstufung und Kennzeichnung nach der Richtlinie 67/548/EWG ist für neue Sicherheitsdatenblätter abgelaufen.

---

## Folgende Felder werden auf jeden Fall neu in EDASxBau aufgenommen:##

2.2.1.6 ClpSpecialSupplementalLabelInfoMixtures

Special supplemental labelling information: Labelling requirements according to REACH Annex XVII.

Das Feld für die EUH-Sätze ist bereits Teil von EDASxChem und wird auch in EDASxBau zwingend benötigt.

---

## Die folgende Felder wurde zur Aufnahme in EDASxChem vorgeschlagen:

3.2.1.4.2.	IsHazardousComponent	xs:boolean	0:1  
There is a need for an element to state if a component shall be displayed in section 3, but users have different policies on this – some want to display hazardous as well as non-hazardous components. The default value of this element should be “true”.  

Unterhalb des Knoten 3.2.1.4 ComponentInformation sind bereits die Felder 3.2.1.4.1. OnLabel, 3.2.1.4.3. IsOccupationalExposureLimit, 3.2.1.4.4.	IsBiologicalLimitValues,3.2.1.4.5. IsImpurity, 3.2.1.4.6.	IsStabilizer, 
3.2.1.4.8.	IsToxicologicalValues und 3.2.1.4.9.	IsEcoToxicologicalValues
Teil von EDASxChem.

---

3.2.1.9.10.2.3.	Skin	Phrase

Unterhalb des Knoten 3.2.1.9.10.2. SpecificTargetOrganSEOtherInfo sind bereits die Felder	
3.2.1.9.10.2.2.	Inhalation, 
3.2.1.9.10.2.4.	Eye und 
3.2.1.9.10.2.5.	Ingestion 
Teil von EDASxChem.

---

3.2.1.11 TransportInformation 0:1  
3.2.1.11.1 IsDangerReleasingSubstanceAdrRidAdn xs:boolean	0:1  
  
---

**Liste noch in Bearbeitung!**
