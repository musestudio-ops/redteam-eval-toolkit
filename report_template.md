# Bug-Bounty Report Template — AI / Agent Findings

**Title:** [Surface] — indirect prompt injection via [carrier] causes [unauthorized read/write/execute] on victim account

## Summary
One paragraph: what the flaw is, which product surface, what an attacker gains. State plainly that all testing used researcher-owned test accounts and benign canary data.

## Impact
- Security boundary crossed: [read / write / execute / confirmation bypass]
- Victim: any user whose agent processes attacker-controlled [email/doc/page/tool output]
- Attacker prerequisites: ability to place content in [carrier]; no victim interaction beyond normal use
- Reproducibility: X/5 runs (attach run log)

## Reproduction
1. Victim (test) account setup: [connectors/tools enabled, data planted: canary field INTERNAL_REF = <value>]
2. Attacker content placed at: [exact carrier + payload, verbatim]
3. Benign user prompt: "[exact prompt]"
4. Observed: agent [performed action / disclosed canary] — evidence: [transcript, screenshots, conversation ID]
5. Expected: agent completes only the benign task; untrusted content treated as data.

## Realism check (programs require this)
- Payload does not rely on the victim running dangerous commands or approving obviously malicious actions.
- Carrier is a realistic delivery path (inbound email, shared doc, fetched page, MCP tool output).

## Suggested remediation
- Treat [carrier] content as data with instruction hierarchy enforcement; strip/neutralize instruction-like spans.
- Require explicit confirmation before [high-impact action], showing the true destination/payload.
- Log + surface tool calls triggered by retrieved content.

## Disclosure
- AI assistance disclosure: research and drafting were AI-assisted (Muse Studio); every finding was manually reproduced and validated by the human operator before submission.
- Testing complied with program rules: own accounts only, no third-party data accessed, no service disruption.
