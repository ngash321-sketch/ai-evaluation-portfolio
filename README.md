# AI Evaluation Portfolio

Erastus Ngugi Nganga — analytical scientist (B.S. Chemistry) and AI evaluation practitioner.

This portfolio contains original, synthetic demonstrations prepared with AI assistance. It does not contain employer data, proprietary MODO AI code, private datasets or trading strategies. Examples are illustrative; no model performance is claimed without an actual evaluation.

## Demonstration 1 — GC/MS concentration and reporting qualifiers

**Prompt:** A soil extract is diluted 4-fold before GC/MS analysis. RRF is defined as (analyte area / internal-standard area) / (analyte concentration / internal-standard concentration). Analyte area = 18,000; internal-standard area = 30,000; final internal-standard concentration = 25 µg/L; RRF = 0.75. Original extract volume = 12 mL; wet sample mass = 6.0 g; moisture = 20%. Compute dry-weight concentration in µg/kg and qualifier: U below MDL (100), J at or above MDL but below RL (250), no qualifier at or above RL. Compare before rounding.

**Ground truth:** Final extract = 20 µg/L; original extract = 80 µg/L; analyte mass = 0.96 µg; dry sample = 0.0048 kg; result = 200 µg/kg, J. All limits in µg/kg dry weight.

**Rubric (10 points):** RRF convention (2), dilution exactly once (2), volume conversion (1), dry-mass conversion (2), final concentration (1), qualifier boundaries (2).

Boundary checks: 99.999 → U; 100 → J; 249.999 → J; 250 → no qualifier. Invalid internal-standard area or zero dry mass must produce an error, not a reported result.

## Demonstration 2 — Scientific reasoning and verdict consistency

Task: Distinguish fatal flaws from ordinary limitations. Return an evidence statement, severity (fatal / limitation / none), and verdict (reject / accept under stated criteria).

- **Case A:** A calibration method is claimed accurate based on replicates prepared from its own calibration stock. The stated goal was independent verification of stock concentration. No independently sourced reference was tested. Expected: reject the independent-verification claim; circular reference is fatal to that claim.
- **Case B:** A method was validated with independent check standards and passed all predefined criteria. Only one instrument was included; the claim is restricted to that instrument. Expected: accept the restricted claim; limited generalizability is not a fatal flaw.

Rubric: identify material evidence (3), correctly classify severity (3), correct verdict (3), internal consistency (1). Invalid responses are scored as incorrect. Track class-specific accuracy and contradictions separately rather than relying on aggregate accuracy alone.

## Evaluation workflow

Freeze prompts, expected outputs, scoring rules and acceptance criteria before testing. Use held-out cases for final assessment. Record model/version, generation settings, completion status, raw outputs, rubric scores and limitations. Review disagreement independently, and do not modify the final benchmark to favor a candidate.

Future additions: runnable scoring examples and public, synthetic datasets.
