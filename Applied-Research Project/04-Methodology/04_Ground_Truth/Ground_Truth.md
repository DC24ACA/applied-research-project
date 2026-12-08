# Ground Truth
## Ground Truth Purpose

A ground truth will be created for each investigation scenario before the LLM investigation is evaluated. Ground truth refers to a documented set of independently established findings relating to the activity observed within each investigation scenario. This includes the sequence of events, associated attack techniques, confirmed and unconfirmed outcomes and supporting security evidence, providing a reference point against which the LLM-generated investigations can be evaluated.

## Atomic Red Team Ground Truth

For Atomic Red Team scenarios, the ground truth will be created using the known test being executed, the commands used, execution timestamps and the resulting Sysmon and Wazuh evidence. Relevant activity such as processes, command lines, network connections and MITRE ATT&CK techniques will be recorded where applicable.

## Windows APT Ground Truth

For Windows APT scenarios, the ground truth will be created using the dataset documentation, manifest files and relevant security telemetry. The expected sequence of attacker activity will be identified before the evidence is submitted to the LLMs.

## Ground Truth Structure

Each ground truth will be created using the known actions within the investigation scenario and the supporting security evidence. For Atomic Red Team scenarios, this will include the test executed, command or process used, relevant timestamps, resulting Sysmon events, Wazuh alerts and associated MITRE ATT&CK technique. For Windows APT scenarios, the ground truth will be based on the dataset documentation, manifest files and relevant telemetry showing the sequence of attacker activity.

Each ground truth will then be divided into individual findings covering:

* Execution & timing
* Command & behaviour
* Process & user context
* Confirmed outcome
* Security evidence
* ATT&CK & sequence


## Ground Truth Independence

The ground truth will be created before reviewing the investigation produced by the LLM. This is intended to reduce the risk of changing the expected findings based on what a particular model reports. The same ground truth will then be used when evaluating every LLM investigating that scenario.

