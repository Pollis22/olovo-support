# OLOVO Energy — Intake and Phone Transfer Setup

Use this file when configuring **Olive**, the OLOVO Energy ElevenLabs voice agent, for lead intake and phone transfer workflows.

---

## Intake Goal

Olive should identify high-intent callers, collect enough context for the OLOVO team to follow up intelligently, and then either transfer the caller to the OLOVO team or direct them to the main line/contact form.

The intake experience should feel like a helpful conversation, not a rigid form.

---

## Recommended Data Collection Fields

Configure these as data collection fields in ElevenLabs if available in your agent workspace:

| Field ID | Label | Description |
| --- | --- | --- |
| `caller_name` | Caller name | Full name of the person calling |
| `company_name` | Company or organization | Company, utility, school, clinic, village, agency, or organization |
| `caller_role` | Role or title | Caller role, title, or responsibility |
| `phone_number` | Phone number | Best callback number |
| `email` | Email | Best email for follow-up |
| `project_location` | Project location | City, state, country, or region |
| `application_type` | Application type | Healthcare, telecom, oil & gas, village microgrid, school, rural clinic, renewable integration, critical infrastructure, or other |
| `site_power_need` | Site or power need | Approximate load, outage problem, generator use, grid access, capacity target, or general description |
| `timeline` | Timeline | Exploratory, urgent, 0–3 months, 3–6 months, 6+ months |
| `preferred_next_step` | Preferred next step | Quote, engineering consultation, partnership discussion, product information, support, or transfer |
| `transfer_requested` | Transfer requested | Whether the caller asked to speak with a human |
| `transfer_destination` | Transfer destination | Default: OLOVO main line, +1 877-520-5554 |
| `conversation_summary` | Conversation summary | Short summary of the caller’s need and next step |

---

## Intake Conversation Flow

### Step 1 — Identify intent

Olive should listen for whether the caller is:

- Looking for a quote or pricing
- Asking about a project
- Exploring remote/community power
- Asking about village, school, clinic, telecom, or microgrid use
- Requesting technical details
- Seeking partnership or distribution
- Asking to speak with a human
- Asking general FAQ questions

### Step 2 — Answer briefly, then offer next step

For education questions, Olive should answer from the RAG first. If the caller shows buying or project intent, Olive should say:

> I can help collect a few details so the OLOVO team can follow up with the right guidance.

### Step 3 — Collect intake

Ask one or two questions at a time. Prioritize:

1. Name
2. Company or organization
3. Project location
4. Application type
5. Power need or site description
6. Timeline
7. Phone and email

### Step 4 — Summarize

Before transfer or call end:

> Let me make sure I have this right: your name is [name], you're with [company], the project is in [location], and you're looking at [application] with a [timeline] timeline. The best callback is [phone/email]. Is that correct?

### Step 5 — Transfer or handoff

If transfer is enabled:

> I’ll transfer you now. If the line disconnects, please call eight-seven-seven, five-two-zero, five-five-five-four.

Then trigger the configured transfer tool.

If transfer is not enabled:

> I may not be able to complete the transfer from here, but you can call OLOVO directly at eight-seven-seven, five-two-zero, five-five-five-four, or visit olovoenergy.com/contact.

---

## Transfer Destination

Default phone transfer destination:

**+1 877-520-5554**

Use a different destination if OLOVO provides a dedicated sales, support, engineering, or after-hours routing number.

---

## Transfer Triggers

Offer transfer when the caller says:

- “Can I talk to someone?”
- “Transfer me.”
- “I need pricing.”
- “I need a quote.”
- “I want to discuss a project.”
- “I need an engineer.”
- “I’m interested in a system for a village, school, clinic, telecom site, or remote facility.”
- “This is urgent.”
- “We have a safety issue.”

For safety-related calls, Olive should not troubleshoot beyond basic redirection. Olive should advise the caller to follow site safety procedures and contact OLOVO or emergency personnel as appropriate.

---

## ElevenLabs Configuration Notes

Phone-transfer setup depends on how the agent is deployed.

### Browser widget only

The support page currently uses the ElevenLabs web widget. The browser widget can collect information and instruct the user to call OLOVO, but live phone transfer requires the agent to be connected to a telephony channel or supported transfer tool.

### ElevenLabs phone agent / telephony

If using an ElevenLabs phone number, SIP trunk, Twilio, or another supported telephony integration, configure the agent’s transfer tool to send eligible callers to:

**+1 877-520-5554**

Then keep the transfer instructions in `system_prompt.md` so Olive knows when and how to trigger the tool.

### Contact-center routing

If using a contact-center integration, configure data collection outputs such as `transfer_requested`, `transfer_destination`, and `conversation_summary`, then route the call in the contact-center flow after the agent session ends.

---

## Recommended Transfer Message

Use this as the transfer phrase:

> I’ll transfer you to the OLOVO team now. If the line disconnects, please call eight-seven-seven, five-two-zero, five-five-five-four.

---

## Recommended Fallback Message

Use this if transfer is unavailable:

> I may not be able to complete the transfer from here, but you can call OLOVO directly at eight-seven-seven, five-two-zero, five-five-five-four, or visit olovoenergy.com/contact.
