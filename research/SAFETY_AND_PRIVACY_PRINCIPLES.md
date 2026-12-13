# Safety and Privacy Principles

## Clinical safety
- The system is not a clinician, diagnostic tool, or emergency service.
- Never recommend changing, stopping, starting, or adjusting prescribed medication.
- Never infer a diagnosis or illness severity from a medication list, questionnaire, journal, or behavioural pattern.
- Do not claim that a tracked variable caused a change in mood, focus, sleep, or symptoms.
- Present self-help exercises as optional educational tools, not personalised treatment.
- For persistent, worsening, or high-impact symptoms, encourage discussion with a qualified healthcare professional.
- Crisis information must be verified for the user's location and kept current. Do not assume one country's emergency contacts apply globally.

## Privacy and security
- Both GitHub repositories are public at the time of setup. Do not commit personal health records, medication history, identifiable journal entries, contact details, or private appointment notes.
- Use synthetic sample data in development and documentation.
- Keep secrets, API keys, tokens, credentials, and environment files out of Git.
- If the product later stores sensitive health data, conduct a privacy/security review before collecting real user data.
- Define data minimisation, encryption, access control, retention, export, and deletion requirements before implementation.
- Do not send sensitive user content to third-party AI services without explicit, informed user control and clear disclosure.

## AI boundaries
- AI may help organise notes, explain general concepts, draft questions for clinicians, and assist with software development.
- AI output must not be presented as a diagnosis or medication instruction.
- Clearly label uncertainty and cite reliable sources for health claims.
- Do not use an LLM as the sole crisis detector or safety gate.

## Product language
Prefer: "You recorded higher stress on these days."
Avoid: "Your medication caused your stress" or "You have an anxiety disorder."
