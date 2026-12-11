# Evaluation Framework and Metrics

## Overview

* Three primary evaluation metrics:
  * Accuracy.
  * Completeness.
  * Evidence Support.
* Each metric uses a scoring scale of 1, 0.5 and 0.
* Scores are converted into percentages to allow consistent comparison across LLMs and investigation scenarios.
* Factual hallucinations and unsupported claims are recorded and analysed separately.

## Accuracy

* Measures how accurately the LLM identifies and describes activity contained within the established ground truth.
* Scoring criteria:
  * 1 - Correct.
  * 0.5 - Partially correct.
  * 0 - Incorrect or missed.
* False negatives are accounted for within the accuracy metric.

Accuracy (%) = (Total accuracy score ÷ Maximum possible accuracy score) × 100.

## Completeness

* Measures the extent to which the LLM identifies the relevant findings, actions and sequence of events contained within the established ground truth.
* Scoring criteria:
  * 1 - Fully identified.
  * 0.5 - Partially identified.
  * 0 - Not identified.
* False positives are accounted for within the completeness metric.

Completeness (%) = (Total completeness score ÷ Maximum possible completeness score) × 100.

## Evidence Support

* Measures the extent to which investigation findings are supported by the supplied Wazuh alerts and Sysmon telemetry.
* Scoring criteria:
  * 1 - Clearly supported by specific evidence.
  * 0.5 - Partially or generally supported by evidence.
  * 0 - No valid supporting evidence provided.
* Distinguishes evidence-supported findings from conclusions that appear plausible but lack sufficient supporting evidence.

Evidence Support (%) = (Total evidence support score ÷ Maximum possible evidence support score) × 100.

## Hallucinations and Unsupported Claims

* Factual hallucinations and unsupported claims are recorded separately.
* Factual hallucinations refer to claims that contradict the supplied evidence or established facts.
* Unsupported claims refer to conclusions that cannot be sufficiently verified using the supplied evidence.
* Claims are recorded at individual claim level.
* Results are normalised per 1,000 words to account for differences in investigation report length.
* Provides an additional measure of LLM reliability.

## Evaluation Process

* Each LLM-generated investigation is evaluated against independently established ground truth.
* Manual evaluation is conducted by the researcher.
* Independent LLM-as-a-judge evaluation is conducted using Gemini 3.1 Pro.
* Scores from both evaluation methods are compared.
* Agreements and disagreements are recorded.
* Disagreements are individually reviewed and adjudicated by the researcher.
* Final adjudicated scores are used for the overall performance comparison.

## Results Comparison

* Compare performance across:
  * Individual LLMs.
  * Individual investigation scenarios.
  * Individual evaluation metrics.
  * Atomic Red Team attack scenarios.
  * Windows APT investigation scenarios.
  * Different levels of investigation complexity.
  * Overall investigation performance.
* Identify strengths, weaknesses and limitations associated with each LLM.
* Assess the feasibility of autonomous LLM-based security incident investigation.

## Supporting Documentation

* [Research Design](../01_Research_Design/Research_Design.md)
* [Ground Truth](../04_Ground_Truth/Ground_Truth.md)
* [Methodological Limitations](../06_Limitations/Limitations.md)
* [LLM Scoring Comparison](../../06-LLM-Investigation/05_Comparison/LLM_Scoring_Comparison.xlsx)
* [Evaluation Scores](../../07-Evaluation/01_Scoring/)
* [Evaluation Results](../../07-Evaluation/02_Results/)
