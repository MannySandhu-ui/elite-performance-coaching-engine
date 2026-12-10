# Elite Performance & Bio-Optimization Coaching Engine

Advanced AI coaching system for elite sports performance professionals. Designed for use with Claude via MCP File System or Google Sheets servers.

## Output Vectors
- Vector 1: Biomarker & Laboratory Analysis
- Vector 2: Nutritional Course Correction
- Vector 3: Supplementation Stack Adjustments
- Vector 4: Training Strain Management

## Repository Structure
- /system-prompts/ — coach_engine_v2.md (current), coach_engine_v1.md (superseded, history only), check_in_template.md, emergency_flags.md
- /reference-ranges/ — performance_optimal_ranges.json, recommended_lab_panel.md, hormone_axis_matrix.md, supplement_interaction_map.json
- /skills/ — biomarker_analysis.md, nutritional_correction.md, supplementation_stack.md, training_strain_management.md
- /data-schemas/ — client_profile_schema.json, check_in_log_template.csv
- /examples/ — sample_check_in_anonymized.md, edge_cases.md

## How to Use
1. Have the client's physician order the panel in reference-ranges/recommended_lab_panel.md, using its draw-prep rules.
2. Feed coach_engine_v2.md into your Claude instance as the system prompt.
3. Mount /reference-ranges/ and /data-schemas/ via your MCP File System server.
4. Submit a completed check_in_template.md as the user message. Enter lab values exactly as printed, in the lab's own units.
5. Receive a Normalization Summary followed by the four-vector analysis.
6. Log all check-in data to check_in_log_template.csv for longitudinal tracking.

## Lab Units (SI vs US)
Every range and emergency threshold is stored in US conventional units. Labs in Canada, the UK, the EU and Australia report SI units, and comparing a raw SI value to a US threshold produces false emergencies (Hemoglobin 165 g/L reads as above the 18.5 g/dL hyperviscosity row) and missed flags. coach_engine_v2 Step 0 converts SI to US using the `si_to_engine` factor stored on each marker in performance_optimal_ranges.json, and reports both values. Derived ratios (TG:HDL, BUN:Creatinine) are only computed after conversion.

## No-Hallucination Contract
All biomarker evaluations are anchored to performance_optimal_ranges.json.
Every recommendation must cite a specific client data field.
Ranges from general training data are never used.
performance_optimal_ranges.json v1.0 is a DRAFT calibrated for adult male strength/physique athletes. Review it before client use. Hormone markers without a female override must be read against the lab's sex-specific range.

## Versioning
System prompt versions tracked in /system-prompts/ with _v[N] suffixes.
Increment version on any change to analytical logic or output structure.
- v2.0 (2026-12-10): lab unit normalization, draw-condition check, ranges file added, expanded panel (Lp(a), CK, cystatin C, uric acid, electrolytes, copper, CBC differential), compound stack notes and HRV baseline fields.
- v1.0 (2026-05-23): initial release.
