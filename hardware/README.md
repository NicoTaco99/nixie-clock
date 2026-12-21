# Hardware

## Folder contents

|Path|What it is|
|-|-|
|`KiCad/Nixie Clock Schematic.kicad_pro`|KiCad project file, with the schematic (`.kicad_sch`) and PCB (`.kicad_pcb`) next to it|
|`KiCad/NixieTubePart.kicad_sym`|IN-14 tube symbol|
|`KiCad/tlnixie.pretty/`|IN-14 tube footprint|
|`KiCad/SamacSys_Parts.pretty/` and `.3dshapes/`|Coilcraft MSS1278H inductor (L2) footprint and 3D model|
|`KiCad/NX-SZP-IN14-v01.step`|IN-14 tube 3D model|
|`KiCad/fp-lib-table` and `sym-lib-table`|Link the custom libraries to the project, so nothing needs to be installed|
|`Fabrication Files/NixieClock_Gerbers.zip`|Gerber and drill files to upload to a PCB manufacturer|
|`Fabrication Files/Nixie_Clock_BOM.csv`|Bill of materials exported from KiCad: references, quantities, values and footprints|
|`Fabrication Files/Nixie_Clock_BOM_Part_Numbers.xlsx`|Same parts with manufacturer part numbers and DigiKey or Octopart links, for ordering|
|`Fabrication Files/NixieClock_Schematic.pdf`|Schematic as a PDF, for viewing without KiCad|

The project was made with KiCad 10.

## Ordering the PCB

1. Go to JLCPCB (or any PCB manufacturer) and upload `Fabrication Files/NixieClock_Gerbers.zip`.
2. Use these settings (the ones we quoted):

|Setting|Value|
|-|-|
|Layers|2|
|Size|153.2 × 65.4 mm (detected from the Gerbers)|
|Material and thickness|FR-4, 1.6 mm|
|Copper|1 oz|
|Solder mask and silkscreen|Black and white (any color works)|
|Surface finish|OSP or HASL|
|Quantity|5 (the minimum)|

Our quote was $8.90 for five boards plus $24.82 shipping.

