# Spectrometer Hardware

The TCD1304DG interface board connects a linear CCD to an external STM32F407 development board through a 10-pin IDC connector. The STM32 supplies the timing and samples the conditioned output. The interface board supplies the CCD, drives its clock inputs, and conditions the analog waveform.

## Circuit and layout

| Block | Design |
| --- | --- |
| CCD timing | A 4.2 V SN74LV4T125 translates the STM32's 3.3 V ΦM, ICG, and SH signals. Two buffered outputs share the SH load through individual series resistors. |
| Analog front end | Two OPA350 stages buffer the CCD output and apply adjustable offset and gain. An RC network conditions the output for the STM32's PC0 ADC input. |
| Power | A filtered 5 V input feeds the 4.2 V and 3.3 V analog regulators. A ferrite bead separates the 4.2 V clock rail. |
| Four-layer PCB | The 90 × 65 mm layout uses top-side components and signals, an inner ground reference, split inner power copper, and a bottom ground pour with short routing crossovers. |

![Four copper layers with power regions and key signal paths marked](figures/pcb-stackup.jpg)

## Open the design

Use KiCad 10 with its standard symbol and footprint libraries. Open [`tcd1304_spectrometer.kicad_pro`](kicad/tcd1304_spectrometer.kicad_pro) from the cloned repository so the project-local CCD symbols resolve correctly.

- [Editable schematic](kicad/tcd1304_spectrometer.kicad_sch) and [schematic PDF](figures/schematic.pdf)
- [Editable PCB layout](kicad/tcd1304_spectrometer.kicad_pcb)

## Verification and build status

| Check | Recorded result |
| --- | --- |
| [KiCad ERC](validation/erc-report.txt) | Zero reported errors or warnings under the project settings. The report records the excluded checks. |
| [KiCad DRC](validation/drc-report.txt) | Zero reported violations, unrouted connections, and schematic parity errors. |
| [LTspice](validation/ltspice-summary.json) | Four simulation groups cover analog conditioning, ADC sampling and power-off behavior, clock edges, and power filtering. |

The v0.6 design package is at manufacturing-preview stage. Assembly and bench measurements are pending for this revision. The BOM uses provisional sourcing fields.

- [Grouped BOM](manufacturing-preview/bom-grouped.csv), [SMT BOM](manufacturing-preview/bom-smt.csv), and [hand-assembly BOM](manufacturing-preview/bom-hand.csv)
- [Placement preview](manufacturing-preview/placement.csv) and [Gerber and drill preview](manufacturing-preview/gerber-and-drill.zip)
