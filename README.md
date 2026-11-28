# n8n AI Lead Qualification Bot (Arabic & English)

![AI Lead Qualification Bot](cover.png)

An n8n workflow that scores every new lead **0-100 (BANT)**, sorts it into **HOT / WARM / COLD**, and replies in the lead's own language (**Arabic or English**).

> This repository is a **showcase** (description + screenshots). The ready-to-import workflow JSON and the 7-page setup guide are sold separately, see below.

## The problem

Most leads from a website form or WhatsApp are not ready to buy. Sorting them by hand takes time, and the hot ones wait too long for an answer.

## The solution

An n8n workflow that reads each lead, lets OpenAI extract the facts, **validates and scores the result in code**, routes the lead by score, logs everything to Google Sheets and replies on the same channel.

## How it works

1. **Lead in:** from the built-in **n8n web form**, a **webhook** (website, CRM, test tool) or the **WhatsApp Business Cloud API**.
2. **Normalize + language:** one lead shape for all channels; Arabic vs English is detected automatically (an explicit `language` field wins).
3. **AI extraction:** OpenAI (gpt-5-mini by default) returns strict JSON: need, budget, timeline, decision-maker, urgency, BANT points and up to 2 follow-up questions in the lead's language.
4. **Validate + score:** a code step checks the JSON, clamps each value to its maximum and **computes the total itself**. Rubric: Budget 30 · Authority 20 · Need 25 · Timeline 25 = 100. If the AI fails, a transparent rule-based fallback scores the lead, so no lead is lost.
5. **Route by score:**
   - **HOT (70+)** → owner alert by Gmail (optional WhatsApp alert)
   - **WARM (40-69)** → nurture list with a follow-up date 3 days later
   - **COLD (<40)** → polite reply with questions
6. **Log:** every lead goes to Google Sheets with score, tier, reason, questions and reply.
7. **Reply on the same channel:** JSON for the webhook, a thank-you page for the form, or a WhatsApp message.
8. **Daily 9:00 reminder:** one email listing the WARM leads whose follow-up date has arrived.

## Architecture

```
n8n Form ──┐
Webhook ───┼─> Normalize + detect language ─> OpenAI (strict JSON) ─> Validate & score (code, fallback rules)
WhatsApp ──┘                                                                   │
                                                  ┌──── HOT 70+  ─> Owner alert (Gmail / WhatsApp)
                                                  ├──── WARM 40-69 ─> Nurture list (+3 days)
                                                  └──── COLD <40 ─> Polite reply
                                                                   │
                                          Log to Google Sheets ─> Reply on the same channel

Schedule (daily 9:00) ─> Read nurture list ─> Email WARM leads due today
```

![How it works](how-it-works.png)

![Real test run with 3 leads](test-results.png)

## Tech stack

n8n · OpenAI (gpt-5-mini) · WhatsApp Business Cloud API · Gmail · Google Sheets · n8n Form & Webhook · Schedule trigger · JavaScript (Code nodes)

## Demo notes

- 🎬 Short demo video (about 20 seconds, no audio): [demo.mp4](demo.mp4)
- Tested end-to-end on n8n Cloud with 3 sample leads (Arabic HOT, English WARM, Arabic COLD); the names in the test screenshot are fictional sample data.
- AI scores are suggestions and can vary by a few points between runs; the total is always computed in code.
- Honest limits: no CRM connection out of the box (leads are logged in Google Sheets), each lead is answered only on the channel it came from.

## Get the template

**Get the ready-to-import template + setup guide:** https://elshmyad.gumroad.com/l/chvqpa

## Need it customized?

Need it customized for your business (your rubric, your CRM, your channels)? **Contact me on Upwork:** https://www.upwork.com/freelancers/~011bcf410d0f89e768
