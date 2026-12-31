# n8n backup, 31 December 2026: restore guide

11 workflows and 11 data tables, saved before the n8n trial account was reset.
There are no tokens, passwords, credential ids, account ids or personal data in this folder. Placeholders show where to add your own.

## Restore in this order

**1. Create the data tables first.** The workflows find their tables by name.
In n8n open **Data tables > Create Data table > Import CSV** and choose a file from `data-tables`. Name the table exactly like the file, without `.csv`. Check each column type against the list below.

**2. Add the credentials.** Type keys only inside n8n, never in a chat or a file.

| Credential type in n8n | Name used here | Needed by |
|---|---|---|
| OpenAI | `OpenAI account` | All workflows except 07 |
| WhatsApp Business Cloud | `WhatsApp account` | 01, 02, 03 |
| Google Calendar OAuth2 | (none was attached) | 03 |

**3. Add the variable.** In n8n variables, create `WhatsAppSendAccessToken`. The value must be the word `Bearer`, a space, then your WhatsApp access token. Workflows 01, 02 and 03 use it to download photos and voice notes. If your plan has no variables, use a Header Auth credential in the two HTTP Request nodes instead. Do not paste the token into the node.

**4. Import the workflows.** Create a workflow, open the `⋯` menu, choose **Import from File**, and pick a file from `workflows`. Open every node with a warning and select your credential.

**5. Replace the placeholders** in 01, 02 and 03:

| Placeholder | Where | Replace with |
|---|---|---|
| `REPLACE-WITH-YOUR-...-WEBHOOK-PATH` | Incoming WhatsApp node, Path | A long random path, different in each workflow |
| `YOUR_VERIFY_TOKEN` | If node | Any private word you choose |
| `YOUR_CALENDAR_ID` | Google Calendar node (03 only) | Pick your calendar from the list |

**6. Test before going live.** Run 04 by hand. It answers sample menu questions and sends no WhatsApp message.

**7. Connect Meta.** Publish the one WhatsApp workflow you want to use. In your Meta app open **WhatsApp > Configuration**, then:
   - Callback URL: the **Production URL** from the Incoming WhatsApp node
   - Verify token: the same word as in step 5
   - Subscribe to the `messages` field

   Then send a test message. A Meta app has one callback URL, so only one of 01, 02 and 03 receives messages at a time.

**8. Let Claude work on them again (optional).** Reconnect n8n to Claude and turn on MCP access in each workflow's settings.

## Workflows

| File | What it does | Tables |
|---|---|---|
| 01 Restaurant AI Agent | WhatsApp bot, menu information. Text, photo and voice | Restaurant Menu |
| 02 Restaurant AI Agent - Phase 1 (Menu Info) | Same bot, the Phase 1 copy. **Start with this one** | Restaurant Menu |
| 03 WhatsApp Google Calendar | WhatsApp assistant that reads your calendar | none |
| 04 TEST - Restaurant menu answers | Sample questions, no WhatsApp | Restaurant Menu |
| 05 TEST - Sun 27 order agent | Takes orders, no WhatsApp | Restaurant Menu USD, TEST Restaurant Orders |
| 06 TEST - Mon 28 document chatbot | Answers from a made-up hotel guide | none |
| 07 TEST - Tue 29 bakery orders | Saves an order from a webhook | TEST Bakery Orders |
| 08 TEST - Wed 30 flower shop | Two agents move delivery dates | TEST Flower Orders, TEST Delivery Calendar |
| 09 TEST - Thu 31 agent that remembers customers | Remembers customers in a table | TEST Customer Memory |
| 10 TEST - Fri 1 multi-agent travel team | Lead agent and researcher agent | TEST City Notes |
| 11 TEST - Sat 2 fix the refund agent | Weak agent next to a fixed agent | TEST Shoe Orders, TEST Shoe Orders No Size, TEST Refunds |

01 and 02 are the published versions. 03 is the full editor version, because the published one only handled Meta's verification step.

## Table column types

Every column is **string** except these:

| Table | number | boolean |
|---|---|---|
| Restaurant Menu | price_pkr | is_vegetarian, is_available |
| Restaurant Menu USD | price_usd | is_available |
| TEST Restaurant Orders | total_usd | |
| TEST Shoe Orders, TEST Shoe Orders No Size | price_usd | |
| TEST Refunds | amount_usd | |
| TEST Delivery Calendar | free_slots | |
| TEST Bakery Orders | total_usd | |

`order_no`, `phone`, `size_ordered`, `size_delivered` and the date columns look like numbers or dates but must stay **string**.

## Good to know

- Not saved: past executions, old workflow versions, chat memory, and the secret values themselves.
- New rows get new ids and created dates.
- The names, phone numbers and emails in the TEST tables are made up.
- The If node in 01, 02 and 03 only checks that a verify token was sent, not that it matches. This is how the original worked.
- 08 has fixed dates around 30 December 2026. Update them before you test it again.
