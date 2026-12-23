# WhatsApp Lead Bot

An n8n workflow that answers WhatsApp customers from an FAQ with Google Gemini, understands voice notes, logs every lead in Airtable, and hands the chat to a person when the bot shouldn't answer.

This is a demo. The FAQ inside is for a made-up visa and document services agency.

![The workflow on the n8n canvas](workflow.jpg)

*Rendered from the exported workflow file. The warning icons only mean no credentials are connected in this preview.*

## Flow

```
WhatsApp Trigger
  -> Is a Message?  (ignores status updates)
  -> Text or Voice?
       text  -> Clean Lead Data
       voice -> Get Voice Note URL -> Download Voice Note -> Transcribe Voice Note (Gemini) -> Clean Lead Data
  -> Find Existing Phone (Airtable lookup)
  -> Existing Customer?
       true  -> Update Lead -> Bot Paused?
                                 true  -> stop (a person is handling the chat)
                                 false -> AI Agent
       false -> Create Lead -> AI Agent
  -> AI Agent (Gemini + chat memory + structured output)
  -> Needs Agent?
       true  -> Mark Needs Agent (bot paused) -> Send Handoff Message -> Alert Owner (Gmail, off by default)
       false -> Mark In Progress -> Send Reply
```

## What each step does

| Node | Purpose |
|---|---|
| WhatsApp Trigger / Is a Message? | Receives WhatsApp events and lets only real messages through |
| Text or Voice? | Sends text straight on and voice notes to transcription. Other types, such as photos, are ignored |
| Get Voice Note URL / Download Voice Note / Transcribe Voice Note | Fetches the audio and transcribes it with Gemini, in the language spoken |
| Clean Lead Data | Normalizes the phone number, name and message, adds a timestamp, and holds the Airtable base ID and table name |
| Find Existing Phone / Existing Customer? | Finds the customer's card by phone number, so there is one card per customer |
| Create Lead / Update Lead | Adds a new card, or saves the new message on the existing one |
| Bot Paused? | Keeps the bot quiet while a person handles the chat |
| AI Agent | Answers only from the FAQ and returns `reply`, `name`, `service` and `needs_agent` |
| Chat Memory | Remembers the last 10 exchanges per phone number |
| Mark Needs Agent / Send Handoff Message | Moves the card to **Needs agent**, pauses the bot and tells the customer a person will reply |
| Alert Owner | Optional Gmail alert on handoff. Disabled in this file |
| Mark In Progress / Send Reply | Logs the conversation, moves the card to **In progress** and sends the answer |

## Tested cases

Run on December 23, 2026 with a WhatsApp test number and a live Airtable base. Each case was run once.

| Case | Result | Time |
|---|---|---|
| Text: "Do I need a visa for Japan?" | Answered, and Service set to "Japan tourist visa" | About 10 s |
| Voice note asking for a Japan tourist visa | Understood and answered with the document list. It misspelled the customer's name | About 13 s |
| "Can I talk to a human?" | Card moved to **Needs agent**, bot paused | About 6 s |
| "What documents do I need for a Japan visa?" | Documents listed from the FAQ, card moved to **In progress** | Not timed |
| "How much is your fee?" | Handed to a team member, bot paused | Not timed |

The first three ran with an earlier sample FAQ, and the last two with the FAQ in this file. The Gmail alert was not part of these tests.

## Setup

1. Import `whatsapp-lead-bot.json` into n8n.
2. Create these credentials and pick them in the matching nodes:

   | Credential | Used by | Notes |
   |---|---|---|
   | WhatsApp OAuth API | WhatsApp Trigger | App ID and App Secret of your Meta app |
   | WhatsApp API | Voice note and send nodes | Access token and WhatsApp Business Account ID |
   | Google Gemini API | Transcribe Voice Note, Gemini Chat Model | Key from Google AI Studio |
   | Airtable Personal Access Token | All Airtable nodes | Needs `data.records:read`, `data.records:write` and `schema.bases:read` |
   | Gmail OAuth2 | Alert Owner | Only if you turn the alert on |

3. Create an Airtable table called **Leads** with these fields:

   | Field | Type |
   |---|---|
   | Phone | Single line text |
   | Name | Single line text |
   | Service | Single line text |
   | Status | Single select: New lead, In progress, Needs agent |
   | Bot paused | Checkbox |
   | Last message | Long text |
   | Conversation | Long text |

   A Kanban view grouped by Status gives you the lead board.
4. In **Clean Lead Data**, replace `YOUR_AIRTABLE_BASE_ID` with your base ID (it starts with `app`).
5. In **AI Agent > Options > System Message**, replace the sample FAQ with your own. Keep the Rules at the end.
6. For handoff emails, set your address in **Alert Owner** (it is `owner@example.com`) and enable the node.
7. WhatsApp must be able to reach n8n over public HTTPS. If you self-host, set `WEBHOOK_URL` to your public URL.
8. Publish the workflow, then message your WhatsApp number.

## Good to know

- **Turning the bot back on:** untick **Bot paused** on the customer's card.
- **Memory:** chat memory lives in n8n and clears when n8n restarts. The conversation log stays in Airtable.
- **One webhook per Meta app:** a manual test run can take the webhook over from the published workflow.
- **Visa details:** the Japan requirements are sample content. Check them with the embassy or visa center before real use.

The agent is told to treat customer messages as data, so a message shouldn't be able to change its rules.
