# ElevenLabs Interview Agent (CallKaro AI)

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
   when the conversation starts. The prompt tells the agent to skip any
   variable that is empty or `null`.
6. **Pick a voice.** Choose a female Hindi voice that also pronounces
   English technical terms clearly. The prompt uses feminine verb forms
   for "Riya", so a male voice will sound wrong.
7. **Pick an LLM.** Use a fast model with strong Hindi support. Latency
   matters more than raw reasoning for a voice call.
8. **Enable the End call tool.** In Tools, turn on the built-in `end_call`
   system tool. The prompt calls it after every goodbye line.
9. **Test it.** Use the dashboard's test call and run through the three
   early exits (busy, not interested, wrong person) and one full interview.

## Try it
https://elevenlabs.io/app/talk-to?agent_id=agent_3701m3vaj21ger6bg32mp0p0w3r2&branch_id=agtbrch_1001m3vaj3ajevrsnpy4e8mmdqt7
