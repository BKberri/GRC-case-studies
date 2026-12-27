# Executive Summary
## 2026-12-Incident-AgenticAI-StateUnemploymentFraud

**Bottom line:** Attackers used automated AI "agent" tools to hit unemployment-benefits systems in at least 17 states this month, filing fraudulent claims and changing claimants' banking details at a pace and scale that overwhelmed normal fraud controls. At least nine states took their portals offline, and federal investigators have opened a criminal investigation. The tooling involved — AI agents originally built to test organizations' own defenses — is the same category of threat the federal government warned about just two weeks earlier.

**What happened:** Starting around December 4, automated attacks hit government benefits portals, flooding them with claims and rapidly swapping out claimants' contact and banking information to redirect payments.

**Why it matters:** This is not a hypothetical — it is the first large-scale, real-world confirmation that the AI-agent attack tooling federal agencies warned about in late November is already being used to defraud public systems at scale. Any organization with a self-service portal where customers or claimants can change payment or contact details is exposed to the same pattern: fraud controls built for human-paced abuse will not catch machine-speed automated attacks.

**What we're doing:** Reviewing our own claim/account-update and payment-redirect workflows for the same weakness — specifically, whether banking or contact-detail changes trigger adequate step-up verification — and confirming our fraud-detection thresholds account for machine-speed, not just human-speed, attack patterns.

**Recommended action:** Add out-of-band verification or a hold period for any customer-initiated change to payment or banking details; review fraud-detection alerting thresholds against machine-speed attack timing; brief the incident-response team on this incident as a concrete precedent for the agentic-AI threat category.
