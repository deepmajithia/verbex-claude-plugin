---
name: plate-reader-analysis
description: Turn plate reader data into concentrations. Use when someone has ELISA or other immunoassay readings and wants a standard curve (4PL or 5PL), sample concentrations or to know whether their standards fit, or has BCA or Bradford protein assay readings and wants protein concentrations or how much lysate to load per lane for a western blot.
---

# Plate reader analysis with Verbex Lab Tools

Fitting a curve and back-calculating samples by hand or in a spreadsheet is where results go wrong quietly. The Verbex Lab Tools analysis tools fit the curve, check every standard and report only the samples they can stand behind.

## Pick the tool

| The scientist has | Tool |
| --- | --- |
| ELISA or other immunoassay readings (absorbance, luminescence, fluorescence) | `standard_curve` |
| BCA or Bradford readings, optionally with a protein mass per lane to load | `protein_assay` |

## Steps

1. Collect the readings: the concentration unit, each standard's concentration with its replicate readings, any blanks, and each sample's name, replicate readings and dilution factor. Ask for anything missing, especially the unit and dilution factors. Don't guess them.
2. Call the tool once with all of it. For protein loading, also send the mass per lane (for example 20 µg) and the lane volume.
3. Lead with the verdict on the curve and the sample concentrations, exactly as returned, with units and the same significant figures. If a Verbex card is shown, keep the reply short.
4. Report only the concentrations the tool reports. Samples outside the working range come back flagged, not extrapolated: say so and suggest rerunning them at another dilution.
5. Pass on every flag (failing standards, high replicate CV, hook effect, saturation) and the limits the result used. Describe results as checked by Verbex Lab Tools, not validated.
6. Exclude a standard only when the scientist gives a reason, and pass that reason to the tool. Change the default acceptance limits only when the scientist asks.

Protein concentrations are relative to the standard protein, usually BSA. Results are calculation aids; the scientist checks them against their own lab's requirements.
