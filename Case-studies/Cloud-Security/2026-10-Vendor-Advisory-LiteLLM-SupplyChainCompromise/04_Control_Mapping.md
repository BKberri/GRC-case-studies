# Control Mapping: LiteLLM 1.107.0 Software Supply-Chain Compromise

## NIST CSF 2.0

| Function | Subcategory | Application |
|---|---|---|
| Govern | GV.SC-01, GV.SC-07 | Cybersecurity supply chain risk management strategy and third-party risk monitoring would govern how the organization evaluates and reacts to a compromised upstream AI dependency |
| Identify | ID.RA-01, ID.RA-05 | Vulnerability/compromise identification and risk-prioritization processes drive inventory of affected artifacts across environments |
| Protect | PR.PS-02, PR.PS-03 | Software integrity verification (hash/signature checks) and secure configuration of platforms/software would have reduced the chance of installing the compromised artifact unknowingly |
| Detect | DE.CM-01, DE.CM-09 | Continuous monitoring of networks and computing hardware/software for anomalous behavior parallels the automated scanning (Socket) that flagged the malicious wheels within minutes |
| Respond | RS.MI-01, RS.MI-02 | Incident containment and mitigation activities, including isolating affected hosts/containers and halting further Python execution against compromised artifacts |
| Recover | RC.RP-01 | Recovery plan execution, including rebuilding from reviewed, pinned artifacts and rotating exposed credentials |

## NIST SP 800-53 Rev 5

| Control | Title | Application |
|---|---|---|
| SR-3 | Supply Chain Controls and Processes | Directly applicable — this is a textbook software supply-chain compromise via a compromised release pipeline |
| SR-4 | Provenance | The "Berri-AI/litellm" vs. "BerriAI/litellm" build-provenance anomaly is precisely the class of gap this control addresses |
| SR-11 | Component Authenticity | Verifying published artifacts against intended/authentic source would detect this class of substitution |
| SA-12 | Supply Chain Protection | Organizational-level supply chain protection strategy for third-party software, including AI infrastructure components |
| CM-5 | Access Restrictions for Change | Restricting who/what can authorize a release build maps to the maintainer-side root cause (an unauthorized repository override) |
| IR-4 | Incident Handling | Governs the response: isolation, credential rotation, hunting for IOCs |
| AC-6 | Least Privilege | Separating release credentials from ordinary dependency-install/test credentials, as recommended for the maintainer organization |

## ISO/IEC 27001:2022 Annex A

| Control | Title | Application |
|---|---|---|
| A.5.19 | Information security in supplier relationships | Governs the trust relationship with an open-source AI infrastructure vendor whose pipeline was compromised |
| A.5.21 | Managing information security in the ICT supply chain | Directly applicable to the compromised build/release pipeline |
| A.5.22 | Monitoring, review and change management of supplier services | Would require re-evaluating reliance on a vendor with a second supply-chain incident within one year |
| A.8.19 | Installation of software on operational systems | Governs controlled installation practices (pinning, verification) that mitigate this exact attack vector |
| A.8.28 | Secure coding | Relevant to the maintainer side — secure build-pipeline practices to prevent repository-override abuse |

## CIS Controls v8

| Control | Safeguard | Application |
|---|---|---|
| 2 | 2.1 Establish and Maintain a Software Inventory | Required to identify every environment running the affected LiteLLM version/images |
| 16 | 16.4 Establish and Manage an Inventory of Third-Party Software Components | Directly applicable to tracking AI-orchestration dependencies like LiteLLM |
| 16 | 16.11 Leverage Vetted Modules or Services for Application Security Components | Supports the case for pinned, reviewed artifacts over floating-tag consumption |
| 4 | 4.1 Establish and Maintain a Secure Configuration Process | Supports hash/digest pinning rather than floating-tag reliance |
| 6 | 6.1 Establish an Access Granting Process | Relevant to credential rotation scope across the 16 targeted categories |

## NIST AI RMF

| Function | Application |
|---|---|
| GOVERN 1.5 | Processes for assessing effectiveness of AI risk management, including third-party/supply-chain risk for AI-infrastructure components such as LiteLLM |
| MAP 3.5 | AI system components, including third-party software and orchestration layers, should be mapped and documented so a compromise like this can be scoped quickly |
| MANAGE 2.3 | Mechanisms for responding to and recovering from AI-system incidents, including supply-chain compromises of orchestration/gateway components |

## ISO/IEC 42001:2023

| Clause | Application |
|---|---|
| 8.1 Operational planning and control | Governs third-party/supply-chain component management for AI management systems, directly applicable to an AI-orchestration dependency compromise |
| 6.1.3 Actions to address risks and opportunities (AI-specific) | Supports formal risk treatment for AI-supply-chain recurrence, given this vendor's second incident in one year |

## Compensating Control Note
Organizations unable to immediately audit every build artifact and rotate every potentially-exposed credential category should, at minimum, pin LiteLLM to a known-clean, hash-verified version; block outbound network egress from build and CI environments to unexpected destinations; and prioritize rotation of cloud and CI/CD credentials first, given their disproportionate blast radius relative to the other targeted categories.
