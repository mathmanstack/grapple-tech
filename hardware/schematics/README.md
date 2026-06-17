# Schematics

This folder stores KiCad schematic and library assets for Grapple Tech hardware prototypes.

## Current Prototype

`Basic_setup_v1/` contains the first KiCad project for the basic wearable electronics setup. The important source files are:

- `Basic_setup_v1.kicad_pro`: KiCad project file
- `Basic_setup_v1.kicad_sch`: schematic source
- `Basic_setup_v1.kicad_pcb`: PCB source, currently an early placeholder
- `Basic_setup_v1.kicad_prl`: project local settings

The module files in this folder provide a component symbol, footprint, and 3D model:

- `102010428.kicad_sym`
- `MODULE_102010428.kicad_mod`
- `102010428.step`

## Notes

Do not commit KiCad lock files, auto-save markers, generated footprint caches, or backup zip files. Those are ignored at the repository root.

