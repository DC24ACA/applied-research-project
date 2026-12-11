# Project Risk Register

## Purpose

This risk register documents the main risks identified throughout the Applied Research Project, their potential impact on the research and the measures taken to reduce or manage them.

The register was compiled retrospectively using project documentation, pilot testing, supervisor feedback and methodological decisions.

## Risk 1 - LLM Evidence Processing Limitations

* Likelihood: High
* Impact: High
* Risk: Selected LLMs may be unable to process the complete security evidence supplied, resulting in incomplete or incorrect investigations.
* Mitigation:
  * Conduct preliminary investigations before formal testing.
  * Reduce evidence extraction windows where appropriate.
  * Test alternative file sizes and formats.
  * Consider alternative LLMs if issues remain unresolved.
* Outcome: Gemini (v3.1 Pro) was replaced with Grok (v4.7-High) following repeated timestamp identification errors during preliminary testing using .json file type, despite attempts to reduce file size without altering metadata.
* Status: Mitigated.

## Risk 2 - Variation in LLM Outputs

* Likelihood: High
* Impact: Medium
* Risk: LLMs may produce different investigation reports when provided with identical evidence and instructions.
* Mitigation:
  * Use identical investigation prompts.
  * Provide equivalent security evidence.
  * Conduct investigations in separate clean, temporary sessions.
  * Apply a consistent evaluation framework.
* Outcome: Standardised conditions reduced external factors that could influence LLM outputs. However, obvious variability in LLM-generated responses remains a limitation.
* Status: Partially mitigated.

## Risk 3 - Commercial LLM Updates

* Likelihood: Medium
* Impact: Medium
* Risk: Updates to commercial LLMs may affect investigation performance and reproducibility.
* Mitigation:
  * Record model names and versions.
  * Record relevant model settings and subscription tiers.
  * Document investigation dates.
  * Ensure model version does not automatically change if updates are installed.
* Status: Partially mitigated.

## Risk 4 - Differences Between LLM Capabilities

* Likelihood: High
* Impact: Medium
* Risk: Differences in reasoning capabilities, context limits and available features may affect the fairness of the comparison.
* Mitigation:
  * Comparable subscription tiers along with advanced, high-thinking models used.
  * Provide equivalent evidence and identical instructions.
  * Document model configurations and relevant differences.
* Status: Ongoing limitation.

## Risk 5 - Delays in Ground Truth Creation

* Likelihood: Medium
* Impact: High
* Risk: Establishing independent ground truth for complex Windows APT investigation scenarios may require more time than originally allocated.
* Mitigation:
  * Use Splunk Enterprise to analyse and verify security evidence.
  * Monitor progress against the project timeline.
  * Adjust scheduled tasks where necessary.
* Outcome: Some ground truth creation and Windows APT scenario validation tasks were carried forward from October into November.
* Status: Resolved.

## Risk 6 - Insufficient Security Evidence

* Likelihood: Medium
* Impact: High
* Risk: The selected evidence may not contain sufficient information to establish or verify all investigation findings.
* Mitigation:
  * Validate evidence collection during preliminary testing.
  * Establish independent ground truth before formal investigations.
  * Distinguish confirmed outcomes from attempted or unconfirmed activity.
  * Evaluate evidence support separately.
* Status: Partially mitigated.

## Risk 7 - Prior LLM Knowledge of Public Datasets

* Likelihood: Medium
* Impact: High
* Risk: LLMs may have prior knowledge of Atomic Red Team tests or the publicly available Windows APT dataset.
* Mitigation:
  * Rename selected identifying Atomic Red Team scripts and folders prior to attack execution.
  * Retain the original Wazuh alerts and Sysmon telemetry following evidence collection.
  * Avoid highlighting dataset names, attack techniques or expected findings within the investigation prompt.
  * Instruct LLMs not to rely on outside knowledge of named scenarios or datasets.
  * Require investigation conclusions to be supported by supplied evidence.
  * Conduct investigations in separate, clean temporary sessions.
  * Do not provide the established ground truth to the investigating LLMs.
  * Independently verify existing MITRE ATT&CK classifications against the underlying security evidence.
  * Separately evaluate and record hallucinations and unsupported claims.
* Outcome: Actions were taken to reduce the potential influence of prior knowledge while preserving the integrity of the collected security evidence. Existing MITRE ATT&CK identifiers were retained to reflect the information ordinarily available to SOC analysts. Some identifiers within the Windows APT dataset were identified as incorrect or could not be independently confirmed. However, the influence of prior knowledge acquired during LLM training could not be controlled or independently measured.
* Status: Partially mitigated.
* 
## Risk 8 - Limitations of the Scoring Framework

* Likelihood: High
* Impact: High
* Risk: The original scoring framework may not adequately account for missed activity or incorrectly identified activity, resulting in misleading evaluation scores.
* Mitigation:
  * Review the scoring framework following preliminary evaluation.
  * Incorporate false-negative penalties (missed findings) within completeness.
  * Incorporate false-positive penalties (incorrect findings or claims) within accuracy.
  * Apply the revised scoring framework consistently across all investigations.
* Status: Mitigated.

## Risk 9 - Researcher Subjectivity

* Likelihood: Medium
* Impact: High
* Risk: Manual evaluation may be influenced by researcher interpretation or bias when applying the scoring criteria.
* Mitigation:
  * Establish independent ground truth.
  * Use a structured scoring framework.
  * Introduce independent LLM-as-a-judge evaluation.
  * Compare manual and LLM-generated scores.
  * Document reasoning behind final scoring decisions.
* Status: Partially mitigated.

## Risk 10 - LLM-as-a-Judge Reliability

* Likelihood: Medium
* Impact: High
* Risk: The judging LLM may misinterpret ground truth, apply scoring criteria inconsistently or provide unsupported reasoning.
* Mitigation:
  * Provide the judging model with consistent evaluation instructions.
  * Compare LLM-generated scores against manual scores.
  * Review disagreements individually.
  * Avoid automatically prioritising either evaluation method.
  * Document final score adjudication.
* Status: Partially mitigated.

## Risk 11 - Hallucinations and Unsupported Claims

* Likelihood: High
* Impact: High
* Risk: LLMs may introduce factual inaccuracies or conclusions that are not supported by the supplied security evidence.
* Mitigation:
  * Require evidence-supported conclusions within the investigation prompt.
  * Evaluate accuracy and evidence support separately.
  * Record factual inaccuracies and unsupported claims.
  * Compare claim counts relative to investigation report length.
* Status: Evaluated
  
## Risk 12 - Project Time Management

* Likelihood: Medium
* Impact: High
* Risk: Technical difficulties, evidence preparation and evaluation requirements may delay project completion.
* Mitigation:
  * Establish monthly project milestones.
  * Maintain and update the project timeline.
  * Monitor progress through Supervisor Contact Point meetings.
  * Conduct preliminary testing before formal investigations.
  * Adjust the project timeline where necessary.
* Status: Managed - ongoing until submission.

## Risk 13 - Disclosure of Sensitive Information

* Likelihood: Low
* Impact: High
* Risk: Security evidence supplied to third-party LLM platforms may contain personal or sensitive information.
* Mitigation:
  * Generate experimental evidence within a controlled virtual laboratory.
  * Use a publicly available simulated Windows APT dataset.
  * Review extracted evidence for obvious sensitive information.
  * Consider dataset licensing and ethical requirements.
* Status: Mitigated.

## Supporting Documentation

* [Project Timeline](../03_Timeline/Project_Timeline.md)
* [Supervisor Contact Point (SCP) Logs](../01_Meeting_Notes_%26_Supervisor_Feedback/)
* [Research Design](../../04-Methodology/01_Research_Design/Research_Design.md)
* [Evaluation Framework and Metrics](../../04-Methodology/05_Evaluation_Framework_%26_Metrics/)
* [Pilot Testing and Refinement](../../04-Methodology/06_Limitations/Pilot_Testing_and_Refinement.md)
* [Methodological Limitations](../../04-Methodology/06_Limitations/Limitations.md)

## Summary

Risks were managed throughout the project through preliminary testing, refinement of the methodology, progress monitoring and consistent documentation. Some risks were resolved or reduced through changes to the experimental approach, while others remain inherent limitations associated with LLM-based security investigation and evaluation.

