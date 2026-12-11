# Scoring

## Overview

* Summary scores for each evaluation metric across the six investigation scenarios (S1-S6).
* Includes the three investigating LLMs: ChatGPT 6, Claude Opus 5.5 and Grok 4.7.
* Scores are derived from the individual ground truth evaluations using the established scoring scale of 1, 0.5 and 0.
* Includes manual scores, LLM-as-a-judge scores (Gemini 3.1 Pro) and final adjudicated scores.

## Evaluation Files

### Accuracy.xlsx

* Summary of accuracy scores by LLM and investigation scenario.
* Includes manual, LLM-as-a-judge and final adjudicated scores.

### Completeness.xlsx

* Summary of completeness scores by LLM and investigation scenario.
* Includes manual, LLM-as-a-judge and final adjudicated scores.

### Evidence_Support.xlsx

* Summary of evidence support scores by LLM and investigation scenario.
* Includes manual, LLM-as-a-judge and final adjudicated scores.

### False_Negatives.xlsx

* Records ground truth findings that were missed or partially identified.
* False negatives are accounted for within the accuracy metric.

### False_Positives.xlsx

* Records incorrectly identified or reported findings.
* False positives are accounted for within the completeness metric.

### Hallucinations.xlsx

* Summary of factual inaccuracies and unsupported claims by LLM and investigation scenario.
* Includes the frequency of claims relative to investigation report length.
* Normalised results are presented per 1,000 words.
* Evaluated separately from the three primary evaluation metrics.

## Evaluation Considerations

* False positives and false negatives are incorporated into the established scoring framework.
* Hallucinations and unsupported claims are recorded at claim level.
* Overlap may exist between hallucinations and false positives. These should therefore not be combined into a single count.

## Supporting Documentation

* [LLM Scoring Comparison](../../06-LLM-Investigation/05_Comparison/LLM_Scoring_Comparison.xlsx)
* [Evaluation Framework and Metrics](../../04-Methodology/05_Evaluation_Framework_%26_Metrics/Evaluation_Framework_%26_Metrics.md)
* [Combined Evaluation Results](../02_Results/)
