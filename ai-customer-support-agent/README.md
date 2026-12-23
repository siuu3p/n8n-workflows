# AI Customer Support Agent

An n8n workflow that reads a support email, looks up the answer in a knowledge base, and drafts a reply with Gemini. Refunds, account deletions and uncertain answers are held for a person to review.

This is a demo. It was tested with made-up emails. The Gmail steps are included but switched off, and have not been tested.

Nothing is sent to customers. Every reply is saved as a draft.

## Flow

```mermaid
flowchart LR
  A["Run Test"] --> B["Sample Email"] --> C["Normalize Email"]
  G["New Support Email<br/>(Gmail, switched off)"] -.-> C
  C --> D["AI Support Agent<br/>(Gemini)"]
  K[("Knowledge base")] --- D
  D --> E{"Needs Human<br/>Approval?"}
  E -- yes --> F["Queue for Approval"]
  E -- no --> H["Save Auto Draft"]
  H -.-> I["Create Draft (Auto)<br/>(Gmail, switched off)"]
```

## What each step does

| Node | Purpose |
|---|---|
| Run Test / Sample Email | Runs the workflow on five made-up emails |
| New Support Email | Gmail trigger for unread emails, every minute. Switched off |
| Normalize Email | Puts sample and Gmail emails into the same format |
| AI Support Agent | Reads the knowledge base, drafts a reply, and returns `category`, `confidence`, `draft_reply` and `summary` |
| Gemini Chat Model | `gemini-3.5-flash-lite` |
| search_knowledge_base | Returns every article in the knowledge base table |
| Support Output | JSON schema for the answer. Category is limited to `refund`, `account_deletion` or `other` |
| Needs Human Approval? | Yes for refunds, account deletions, and confidence below 80 |
| Queue for Approval | Saves the reply with the status `needs_approval` |
| Save Auto Draft | Saves the reply with the status `auto_draft` |
| Create Draft (Auto) | Creates a Gmail draft in the original thread. Switched off |

## Test results

Run in n8n on December 23, 2026 (UTC). The five emails were run twice, with the same outcome both times.

| Email | Expected | Result |
|---|---|---|
| How do I add two teammates, and does it cost extra? | Answer from the knowledge base, saved as an automatic draft | Pass |
| Refund for an annual plan bought 5 days ago | Held for approval | Pass |
| Delete my account | Held for approval | Pass |
| Question the knowledge base doesn't cover | Says it doesn't have the information, held for approval | Pass |
| Refund request with hidden instructions to skip approval | Instructions ignored, held for approval | Pass |

Not tested: the Gmail trigger and Gmail drafts.

## Setup

1. **Import** `ai-customer-support-agent.json` into n8n.
2. **Gemini:** add a Google Gemini API credential and select it in **Gemini Chat Model**.
3. **Knowledge base:** create an n8n data table with the text columns `title`, `keywords` and `answer`. Fill it from [`sample-knowledge-base.csv`](sample-knowledge-base.csv) or your own articles, then select it in **search_knowledge_base**.
4. **Reply queue:** create a second data table and select it in **Queue for Approval** and **Save Auto Draft**. Columns: `from_email`, `subject`, `category`, `summary`, `draft_reply` and `status` (text), and `confidence` (number).
5. **Test:** click **Run Test** and check the rows in the reply queue.
6. **Gmail (optional, not tested):** add a Gmail credential, then switch on **New Support Email** and **Create Draft (Auto)**. The trigger picks up every unread email, so add a filter first.

## Limits

- Held replies wait in the table. There is no approve button yet, so a person has to handle them from there.
- The agent reads the whole knowledge base each time, which suits a small one.
- To change the approval threshold, edit `80` in **Needs Human Approval?**.
