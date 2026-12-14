# Small PCB Design Collection

This repository contains several PCB designs created with KiCad, along with OSH Park preview PDFs and manufacturing outputs for some boards.

## Projects

| Project | Design / deliverable | Preview |
| --- | --- | --- |
| AC Power Distributor | [KiCad PCB](AC%20Power%20Distributor/AC_Power_Distributor.kicad_pcb.kicad_pcb) | [OSH Park PDF](AC%20Power%20Distributor/OSH%20Park%20~%20AC_Power_Distributor.kicad_pcb.pdf) |
| DS24V-12V Control Board | [KiCad PCB](DS24V-12V-ControlBoard/DS24V-12V-ControlBoard.kicad_pcb) | [OSH Park PDF](DS24V-12V-ControlBoard/OSH%20Park%20~%20DS24V-12V-ControlBoard.kicad_pcb.pdf) |
| Power Supply | [KiCad PCB](Power%20Supply/PowerSupply.kicad_pcb) | [OSH Park PDF](Power%20Supply/DS-PowerSupply.kicad_pcb.pdf) |
| DRINKSTATION Serial Adapter PCB 1.0 | [Gerber ZIP](Serial%20Adapter%20PCB/DRINKSTATION%20Serial%20Adapter%20PCB%201.0.zip) | [OSH Park PDF](Serial%20Adapter%20PCB/OSH%20Park%20~%20DRINKSTATION%20Serial%20Adapter%20PCB%201.0.pdf) |

## Hardware Photos

[![Controller board and PCB layout](photos/controller-board-and-pcb-layout.png)](photos/controller-board-and-pcb-layout.png)

## Opening the Designs

Open the corresponding `.kicad_pcb` file in KiCad. The designs are currently provided as standalone PCB layout files. To edit schematics or regenerate complete manufacturing data, first check whether the corresponding schematics, project files, and libraries are available.

The ZIP in the Serial Adapter directory contains only Gerber and drill files; it does not include an editable KiCad PCB source file. Before fabrication, verify the layer files, board outline, and drill data against your manufacturer's requirements.

## Safety

The AC Power Distributor involves mains voltage. Before fabrication, testing, or use, have a qualified person review electrical clearances, insulation, grounding, protective components, load ratings, and applicable safety standards. Do not rely on the layout preview alone to determine whether the design is safe.

## License

No repository-wide license is included. Check the rights for each design and asset before using, modifying, or redistributing them.