# Crypto, Web3 & OTC Operations Playbook

This GitHub Wiki is the navigation hub for a fictional customer-operations portfolio. It shows how I structure support workflows, investigate payment and on-chain exceptions, document handoffs, and keep customers updated.

> All people, companies, balances, references, screenshots, and incident details in the samples are invented. The project does not describe an employer's internal policy or production system.

## Review the work

- [Operations Wiki and US onboarding knowledge article](https://github.com/floragois/crypto-otc-operations-playbook/blob/main/wiki/README.md)
- [12 crypto, Web3, fiat, OTC, API, and security workflows](https://github.com/floragois/crypto-otc-operations-playbook/blob/main/processes/README.md)
- [Fictional US business onboarding case](https://github.com/floragois/crypto-otc-operations-playbook/blob/main/examples/us-business-onboarding.md)
- [Fictional Slack and Jira payment exception](https://github.com/floragois/crypto-otc-operations-playbook/blob/main/examples/slack-jira-payment-exception.md)
- [Reusable Slack escalation handoff](https://github.com/floragois/crypto-otc-operations-playbook/blob/main/templates/slack-handoff.md)
- [Reusable Jira issue template](https://github.com/floragois/crypto-otc-operations-playbook/blob/main/templates/jira-issue.md)
- [Customer response macros](https://github.com/floragois/crypto-otc-operations-playbook/tree/main/macros)

## How the samples are organized

1. **Start with intake:** confirm product flow, case reference, amount, currency/asset, network or bank rail, timestamp, and impact.
2. **Check the sources of truth:** internal order/ledger, partner or bank trace, public chain status, and the applicable account workflow.
3. **Choose the action owner:** Customer Support, Payments/Treasury Ops, Digital Asset Ops, Trading/OTC Ops, Compliance, Security, or Engineering.
4. **Document the handoff:** Slack is shown as concise coordination; Jira is shown as the durable owner, status, evidence pointer, and acceptance criteria.
5. **Close the loop:** send a verified customer update, prevent duplicate movement, record the resolution, and capture a process improvement.

## Scope and safety

These are fictional examples built from common, public-facing fintech and digital-asset support patterns. They are not official guidance for any named provider. Actual procedures, supported networks, thresholds, customer eligibility, and service timelines vary by product and jurisdiction and must be verified in the applicable current policy.

No sample requests passwords, MFA codes, seed phrases, private keys, API secrets, or bank login credentials. Sensitive documents belong in a restricted approved system, never in a public repository or an ordinary Slack/Jira thread.