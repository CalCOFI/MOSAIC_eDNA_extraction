---
# MIOP terms
methodology_category: sample extraction and purification
project: CalCOFI 'Omics Lab Protocols
purpose: biodiversity assessment objective [OBI:0001969]
analyses: DNA extraction  [OBI:0000257]
geographic_location: Northeast Pacific Ocean [GAZ:00013765]
broad_scale_environmental_context: marine biome [ENVO:00000447], marine photic zone [ENVO:00000209]
local_environmental_context: oceanic epipelagic zone biome [ENVO:01000035], marine pelagic zone [ENVO:00000208], marine pelagic biome [ENVO:01000023] 
environmental_medium: sea water [ENVO:00002149]
target: deoxyribonucleic acid (DNA) [NCIT:C449]
creator: Nastassia Patin, Eldridge Wisely, Erin Thompson, Garret O'Donnell
materials_required: Environmental water filters; Promega Maxwell® RSC PureWater Kit; Promega Maxwell® RSC 48 Instrument (CAT AS8500); Promega Heater Shaker Magnet Instrument (HSM 3.0, CAT A2715)
skills_required: Sterile technique, pipetting, molecular biology laboratory practices, and operation of the Maxwell® RSC 48
time_required: Instrument run is approximately 40 minutes; total hands-on and pretreatment time depends on filter format and validated workflow, but is approximately 60-90 minutes
personnel_required: 1
language: en
issued:	2026-09-11
audience: scientists
publisher: Scripps Institution of Oceanography, University of California San Diego
hasVersion: 1.1.4
license: CC0 1.0 Universal

# FAIRe terms
samp_vol_we_dna_ext_unit: mL
env_broad_scale: marine biome [ENVO:00000447], marine photic zone [ENVO:00000209]
env_local_scale: marine pelagic zone [ENVO:00000208], marine pelagic biome [ENVO:01000023] 
nucl_acid_ext_lysis: enzymatic | thermal
nucl_acid_ext_sep: magnetic beads
nucl_acid_ext_kit: Promega Maxwell® RSC PureWater Kit (AS2110)
nucl_acid_ext_modify: Modified for filter samples preserved in DNA/RNA Shield
dna_cleanup_0_1: 0
concentration_unit: ng/µl
concentration_method: Qubit 4 Fluorometer with dsDNA High Sensitivity assay  / dsDNA BR assay (if used)


---
<div align="center">
  <img
    height="150"
    alt="CalCOFI Logo"
    src="https://avatars.githubusercontent.com/u/85321592?s=200&v=4"
  />
</div>

# Promega Maxwell® RSC 48 eDNA Extraction Protocol 

**Protocol ID:** CalCOFI eDNA Extraction\
**Version:** 0.2 (BeBOP-formatted draft)\
**Date:** 14 October 2026\
**Status:** Draft for laboratory review and validation

## Abstract
This protocol describes cell lysis, proteinase K digestion and subsequent DNA extraction from PVDF Membrane Filters using the Promega PureWater kit on a Promega Maxwell® RSC 48 Instrument. The procedure takes 60-120 minutes depending on the number of samples. Filters preserved in DNA/RNA Shield are mixed with proteinase K, then heated and shaken using a Promega HSM during an incubation of 55 °C for 25 minutes. The resulting lysate is loaded into PureWater cartridges and purified using the Maxwell RSC 48. Resulting 100µL elutions may be aliquoted, and quantified using a Qubit assay. Resulting elutions are then stored at −20 °C or −80 °C .

## Authors

|**PREPARED BY**|**AFFILIATION**|   **ORCID**|
|----------------------------------|--------------------------------------|---------|
|**Nastassia Patin**|Scripps Institution of Oceanography, UCSD|0000-0001-8522-7682|
|**Eldridge Wisely**|Scripps Institution of Oceanography, UCSD|0009-0001-2784-4778|
|**Erin Thompson**|Scripps Institution of Oceanography, UCSD| 
| **Garret O'Donnell**  | Scripps Institution of Oceanography, UCSD |0009-0003-3710-8576 |


## 1. Background & Rationale
The purpose of this protocol is to standardize and streamline high-throughput environmental DNA (eDNA) extraction using the Promega Maxwell RSC 48 Instrument. eDNA is collected on flat, circular membrane filters preserved and stored in DNA/RNA Shield. The Maxwell system automates the DNA extraction process to improve processing efficiency across large sample batches. The instrument's automated steps have manual analogs that have been reliably implemented at scale with other DNA extraction kits.

Before extraction, frozen samples must be thawed to room temperature (15–30 °C). An extraction-negative control should also be included in each extraction batch to assess potential contamination introduced during sample processing.

## 2. Personnel & Safety

### 2.1 Personnel training & time requirements

One person with molecular biology experience may perform this procedure. Personnel should be trained in sterile technique, pipetting, handling eDNA samples and controls, use of the heater/shaker, and operation of the Maxwell RSC 48 Instrument.

This protocol requires approximately 1.5 hours, including 1 hour for DNA lysis and around 30 minutes for the extraction and purification step. Execution times will vary with experience level and sample load.

### 2.2 Protective equipment & contamination control

-   Users should wear appropriate PPE including gloves, a lab coat, closed-toed shoes, and long-sleeved clothing when handling proteinase K and extraction reagents. Consult the SDS for DNA/RNA Shield and other reagents used in the protocol for specific chemical hazards and spill procedures. 
-   UV light can cause eye and skin damage. Ensure that the hood is closed and that no personnel are exposed to UV light while the UV cycle is operating.
-   Heater/shaker components and sample tubes may be hot after incubation at 55°C; use appropriate caution when handling them.
-   Do not attempt to open the instrument door while it is operating. Follow the manufacturer's procedures for loading, unloading, and stopping the instrument.
-   Treat environmental filters and extraction materials as biological samples and dispose of waste according to laboratory guidelines.
-   Keep sample tubes and reagents protected from contamination. Use a fresh pipette tip for each transfer, and perform all direct manipulations of samples containing eDNA underneath a ventilated hood.
-   Do not run the instrument and PCR hood's sterilization protocols when samples are inside. Exposing samples to UV light will damage the DNA.

## 3. Equipment, Consumables, & Chemicals

| **Description**              | **Product Name and Model**                  | **Manufacturer**    | **Quantity** | **Remark**                              |
|------------------------------|---------------------------------------------|---------------------|--------------|-----------------------------------------|
| **Durable Equipment**         |                                             |                     |              |                                         |
| Extraction Robot                     | Maxwell® RSC 48 Instrument (AS8500)          | Promega   | 1            | Performs DNA extraction and purification. |
| HSM 3.0                    | Heat Shaker Magnet Instrument (A2715)          | Promega   | 1            | Needed for incubation during lysis or digestion steps. |
| Qubit                    | Qubit 4.0 Benchtop fluorometer (Q33238)          | Invitrogen| 1            | Used for DNA concentration quantification. |
| -80°C freezer                 | TSX high-performance -80°C freezer | Fisher Scientific | 1            | Required for sample and reagent storage. |
| PCR Hood                 | MY‑PCR prep station (MY-PCR32) | Mystaire | 1            | Used for any direct manipulation of genetic material (filters, lysate, elutions)|
| Pipettor: 2 - 20 µL| Pipetman P20  (F144056M)| Gilson| 1 | For accurate pipetting of especially small volumes. |
| Pipettor: 20 - 200 µL| Pipetman P200L  (FA10005M)| Gilson| 1 | For accurate pipetting of small volumes. |
| Pipettor: 100-1000 µL | Pipetman P1000 (F144059M)                              | Gilson| 1| For accurate pipetting of larger volumes. |
| Microtube racks               | 96-Well flipper microtube racks             | Fisher Scientific   | 2            | Organizing tubes for extraction process. |
| **Consumable Equipment**      |                                             |                     |              |                                         |
| Extraction Cartridges               | Automated DNA Extraction for Enhanced Water Quality Testing (AS159A)                  | Promega   | N+1            | Supplied with PureWater kits. |
| RSC Plungers            | RSC Plungers (AS1670)                   | Promega   | N+1            | Supplied with PureWater kits. |
| 20 μL pipette tips           | TipOne RPT filter tips 20 μL graduated (1123-1810)    | USA Scientific      | >(N + 1); stock additional tips as needed           | Must be sterile and filtered. |
| 200 μL pipette tips           | TipOne RPT filter tips 200 μL graduated (1180-8810)    | USA Scientific      | >(N + 1); stock additional tips as needed           | Must be sterile and filtered. |
| 1000 μL pipette tips          | TipOne RPT filter tips 1000 μL (1111-2721)             | USA Scientific      | >(N + 1); stock additional tips as needed          | Must be sterile and filtered. |
| 1.5 mL tubes                  | Snap cap DNA LoBind 1.5 mL tubes, PCR-clean (90410) | Eppendorf           | 2N + 1           | Used for DNA extraction and storage; must be sterile. |
| Kimwipes                      | Delicate task wipes (34120)                         | Kimtech             | As needed            | Must be lint-free for cleaning and wiping surfaces. |
| Nitrile gloves                | Powder free nitrile gloves                  | Fisher Scientific   | As needed            | Must be sterilized before use (10% bleach followed by 70% EtOH). |
| Trash bags for BSC            | Teivio 1.2 Gallon 360 Counts Strong Trash Bags | Teivio           | As needed            | For biohazard waste disposal. |
| **Chemicals**                        |                                          |                      |              |                             |
| Proteinase K (20 mg mL⁻¹)            | Proteinase K (PK)  Solution (MC5005)                      | Promega               | 20 × (N + 1) µL     | Supplied in PureWater kits.                |
| Elution buffer            | Elution buffer (A8281)                      | Promega               | 100 × (2N + 1) µL     | Supplied in PureWater kits.                |
| DNA Away            | DNA AWAY™ Surface Decontaminant (2123628)                    | Thermo Scientific               | As needed     | Use sparingly - just a few drops per sterilization.              |
| 10% Bleach Solution|  Splash-Less Concentrated Disinfecting Bleach (895131)| Clorox | As needed | Used sparingly for sterilization of gloves and spills.|


## 4. Procedure

### 4.1 Batch planning & workspace preparation

1.  Clean the bench, sharpies, and hood with DNA Away and UV the hood for 15 minutes. Ensure samples are not within line-of-sight of the UV bulb while the hood is sterilizing.

2. Check that samples have been appropriately pre-processed. Make sure there is at least 400 µL of DNA/RNA Shield included with each filter in the sample tubes. If not, add fresh DNA/RNA Shield in 50µL increments until there is sufficient volume to proceed. No more than **N=31** samples can be extracted at a time. Frozen filters must be allowed to thaw to room temperature, and selected filters must be cut in half depending on storage and archival specifications.  

3. Prepare a daily extraction negative. Fill a single sample tube with 400µL of DNA/RNA Shield. Process the solution as a normal sample.

4. Record the date of extraction and corresponding notes for each filter in the appropriate record sheet. Double check the sample names match the field metadata sheet and any deviations in the naming of the sample tubes vs the sheets are recorded. Add the extraction negative for that day.

5.  Turn on the heater shaker and open Promega HSM3.0 software. Log in to the Promega interface and start the protocol “Extraction Prep”. This protocol should be one extensive heating step followed by 25 minutes of heating and shaking at 55°C. This is just to pre-heat it.

### 4.2 Proteinase K incubation

6.  Add 20 µL of Proteinase K to the 5mL tubes with 400µL of DNA/RNA Shield in them from the field. 

7.  Stop the heater shaker pre-heating protocol run. Place the 5mL tubes in the heater/shaker. Ensure that the aluminum foil wrappers are keeping the 5mL tubes held in place and in contact with the 15mL tube adapter. 

8. Start the incubation protocol. This step should include 25 minutes of heating and shaking at 55°C.

9. Turn on the extraction robot. Open the Maxwell RSC 48 software on the connected tablet.  Verify there are no samples present in the machine. Follow the bootup prompts and run the sterilization protocol.

### 4.3 Prepare instrument & begin extraction

10. When the sterilization protocol is complete, open the door with the button on the screen. Remove the trays and place them in the hood. Wipe them down with DNA Away and a Kimwipe. Use DNA Away sparingly; a little goes a long way.

11. Under the hood, place the unopened PureWater cartridges in the trays and press down to make sure they’re clipped in on both ends. They will only slot into the tray in one orientation. Press in firmly - you should feel a “click” when they are secure.

12. When the heater/shaker protocol is complete, transfer the 5mL tubes to a rack under the hood. Make a note of the order of samples.  

13. One sample at a time, open a cartridge and transfer the sample lysate into **well 1** of the cartridge (furthest away). Perform this step one at a time to keep track of which samples you’ve loaded.

14. Add plungers to **well 8** of each cartridge (closest). Place elution tubes into the racks with the lids and hinges facing outward. Press elution tubes firmly into the rack (they should not be sticking out). 

15. Place the rear rack into the robot **(gently!)** Once the rack is in place, add **100µL** of elution buffer to each of the rear rack’s elution tubes. Afterwards, place the front rack into the robot **(gently!)** and add **100µL** of elution buffer into the front rack’s elution tubes.


16. Using the barcode scanner connected to the Maxwell RSC, start the extraction protocol by scanning the barcode on the kit box. When prompted, confirm the number of racks that contain samples, and execute the extraction protocol on the instrument’s display tablet.

### 4.4 Prepare sample tubes & Qubit assay if applicable

17. While the instrument is running, prepare **2N** 1.5mL tubes under the hood by labeling them with their respective sample names. If desired, divide elution volume into two aliquots; one for long-term preservation and one for immediate use.

**Note:** If performing Qubit quantification post-extraction, this is a good time to prepare buffers and standards. See Qubit assay protocol for more information.

### 4.5 Sample storage & cleanup

18. Open the robot’s door. Transfer the samples to the prepared and labeled 1.5mL tubes. At this point, turn off both instruments unless prepping for another extraction. 

19. Make sure the sample record sheet is completely filled out including the extraction date, personnel, storage location of eluate, extraction notes, and Qubit concentration values if measured.  

20.  Discard disposable materials, including Qubit tubes, into the appropriate lab waste bins. Using a Kimwipe, sanitize exposed surfaces with DNA away.

21. Double check that both instruments are turned off.

## 5. References & Related Material

- Promega Maxwell RSC 48 Instrument user documentation: https://www.promega.com/-/media/files/resources/protocols/technical-manuals/500/tm510-maxwell-rsc-48-instrument-operating-manual.pdf?rev=488e219164634399a9e65b61b74e225a
- Example cruise laboratory metadata Google Sheet (2604): https://docs.google.com/spreadsheets/d/1p69br2wTHLrgWdWTO-LUjDKplgpGKVbFOWEsQhyAnb4/edit?gid=1040061237#gid=1040061237
