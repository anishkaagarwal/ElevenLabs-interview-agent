# ElevenLabs Interview Agent 

A Hinglish voice agent built on ElevenLabs that runs first-round screening
calls for the Forward Deployed Engineer (FDE) Intern role at CallKaro AI.

## What it does
- Runs a 12 to 15 minute interview in Hindi/English (Hinglish)
- Stages: consent, warm-up, project deep-dive, prompt-engineering scenario,
  debugging scenario, client communication, logistics, candidate Q&A
- Honest about being an AI if sincerely asked
- Never reveals scoring or promises selection

## Design choices
- One question per turn, with stage gates so it cannot skip ahead
- Interview questions map directly to the FDE job description
- Devanagari for spoken lines and English for technical terms, so TTS
  pronounces them cleanly
- Guardrails: no sensitive data collection, no discriminatory questions,
  no hiring promises

## Files
- [`system_prompt_hinglish.md`](system_prompt_hinglish.md): the full agent system prompt
- [`first_message.txt`](first_message.txt): the agent's opening line

## Setup
The agent is configured entirely in the ElevenLabs dashboard. No code or
API key is needed to run it.

1. **Create the agent.** In ElevenLabs, open Agents and create a new agent
   from the blank template.
2. **Set the language.** Set the agent's primary language to Hindi. The
   prompt mirrors the candidate and switches to English when they do, so
   add English as an additional language if your plan supports it.
3. **Paste the first message.** Copy [`first_message.txt`](first_message.txt)
   into the First message field.
4. **Paste the system prompt.** Copy all of
   [`system_prompt_hinglish.md`](system_prompt_hinglish.md) into the System
   prompt field.
5. **Add the dynamic variables.** The prompt uses three variables:

   | Variable | Required | Example |
   | --- | --- | --- |
   | `candidate_name` | yes | `Rahul` (first name only) |
   | `role` | no | `Forward Deployed Engineer Intern` |
   | `candidate_background` | no | a two-line resume summary |

   Give each one a test value in the dashboard. In a real call, pass them
   when the conversation starts (see
   [Passing dynamic variables at call start](#passing-dynamic-variables-at-call-start)).
   The prompt tells the agent to skip any variable that is empty or `null`.
6. **Pick a voice.** Choose a female Hindi voice that also pronounces
   English technical terms clearly. The prompt uses feminine verb forms
   for "Riya", so a male voice will sound wrong.
7. **Pick an LLM.** Use a fast model with strong Hindi support. Latency
   matters more than raw reasoning for a voice call.
8. **Enable the End call tool.** In Tools, turn on the built-in `end_call`
   system tool. The prompt calls it after every goodbye line.
9. **Test it.** Use the dashboard's test call and run through the three
   early exits (busy, not interested, wrong person) and one full interview.

## Environment variables

Only the outbound phone call example below needs these. The dashboard
setup, the web widget and the JavaScript SDK with a public agent need none.

| Variable | What it is |
| --- | --- |
| `ELEVENLABS_API_KEY` | Your ElevenLabs API key. Keep it server-side. |
| `ELEVENLABS_AGENT_ID` | The agent's ID (starts with `agent_`). |
| `ELEVENLABS_PHONE_NUMBER_ID` | The ID of the Twilio number connected in ElevenLabs, not the phone number itself. |

Copy [`.env.example`](.env.example) to `.env` and fill in the values.
`.env` is git-ignored, so your key stays out of the repo.

```bash
cp .env.example .env
```

## Passing dynamic variables at call start

Always pass all three keys. If you don't know `role` or
`candidate_background`, send an empty string (`""`) and the agent skips it.
Names are case-sensitive and must match the `{{...}}` placeholders in the
prompt exactly.

**Web widget.** Put the values in the `dynamic-variables` attribute as a JSON
string:

```html
<elevenlabs-convai
  agent-id="YOUR_AGENT_ID"
  dynamic-variables='{"candidate_name": "Rahul", "role": "Forward Deployed Engineer Intern", "candidate_background": "Final-year B.Tech CSE. Built a RAG chatbot over college notices in Python."}'
></elevenlabs-convai>
<script src="https://unpkg.com/@elevenlabs/convai-widget-embed" async type="text/javascript"></script>
```

**JavaScript SDK** (`npm install @elevenlabs/client`):

```js
import { Conversation } from "@elevenlabs/client";

const conversation = await Conversation.startSession({
  agentId: "YOUR_AGENT_ID",
  dynamicVariables: {
    candidate_name: "Rahul",
    role: "Forward Deployed Engineer Intern",
    candidate_background: "Final-year B.Tech CSE. Built a RAG chatbot over college notices in Python.",
  },
});
```

This works with only `agentId` for a public agent. For a private agent, get
a signed URL or conversation token from your backend and pass that instead.

**Outbound phone call** (Twilio number connected in ElevenLabs). This needs
an API key, so call it from your server, never from the browser. It reads
the three values from `.env` (see
[Environment variables](#environment-variables)):

```bash
set -a; source .env; set +a   # load .env into the shell

curl -X POST https://api.elevenlabs.io/v1/convai/twilio/outbound-call \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d @- <<EOF
{
  "agent_id": "$ELEVENLABS_AGENT_ID",
  "agent_phone_number_id": "$ELEVENLABS_PHONE_NUMBER_ID",
  "to_number": "+919876543210",
  "conversation_initiation_client_data": {
    "dynamic_variables": {
      "candidate_name": "Rahul",
      "role": "Forward Deployed Engineer Intern",
      "candidate_background": "Final-year B.Tech CSE. Built a RAG chatbot over college notices in Python."
    }
  }
}
EOF
```

**What a passing test call looks like:** Riya greets the candidate by first
name ("Rahul जी") and never says `{{candidate_name}}` or "null" aloud. When a
background is passed, she asks about it by name in the project deep-dive.
She ends with a goodbye line and then hangs up via `end_call`.

## Try it
https://elevenlabs.io/app/talk-to?agent_id=agent_3701m3vaj21ger6bg32mp0p0w3r2&branch_id=agtbrch_1001m3vaj3ajevrsnpy4e8mmdqt7
