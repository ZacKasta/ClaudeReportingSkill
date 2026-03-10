# 📊 Client Report Email Skill

A Claude skill that reads a client's performance report PDF and drafts a professional, channel-by-channel summary email — ready to send.

---

## How It Works

Upload a PDF report and provide the interactive report link. Claude will:

1. **Read the report** — extracting all platform data, key metrics, and standout content
2. **Research the client** — running a web search to gather business context for personalisation
3. **Draft the email** — a friendly, professional summary broken down by channel
4. **Embed the smart link** — placing the interactive report link directly in the email body

---

## How To Use It

### Step 1 — Upload the PDF
Attach the client's monthly performance report PDF to your Claude conversation. This is the source of all the data — metrics, platforms, top posts, and campaign results will all be pulled directly from the report.

### Step 2 — Provide the Smart Link
Paste the client-facing interactive report link (e.g. from AgencyAnalytics) into the chat. This link will be included in the email so the client can explore the full report themselves.

**Example:**
```
https://social-meteor.agencyanalytics.app/report/14020467/tkn.8f41b83640cd487749464a3ce9604cea
```

### Step 3 — Ask Claude to Draft the Email
Tell Claude who the email is addressed to and ask it to draft the report email.

**Example prompt:**
```
Draft the client report email for Mike and Elouise. 
Report link: https://social-meteor.agencyanalytics.app/report/...
```

Claude will handle the rest — reading the PDF, researching the client, and producing a ready-to-send email draft.

---

## What the Email Includes

- Warm, personalised greeting using the client's first names
- The interactive smart link front and centre
- A bullet-point summary for each social/ad platform in the report
- Standout post callouts with real data from the PDF
- A friendly closing encouraging the client to reach out with questions

---

## Example Output

> **Hey Ben & Lucy,**
>
> Hope you're both well! Please find your February social media report via the link below:
>
> https://social-meteor.agencyanalytics.app/report/...
>
> **Facebook**
> • 'From paddock to picture-perfect' led the way with 484 impressions and 8 likes — great visual storytelling that resonates with the audience.
> • 'Meet the team behind the green' drove 16 clicks — people-first content continues to perform well.
>
> **Facebook Ads**
> • The Hiring Campaign delivered 653 clicks at a very efficient $0.18 CPC from $111.40 in spend.
>
> **Instagram**
> • Reach of 11,996 with engagement up 70%, driven by strong Reel performance.
>
> Happy to walk through any of this — just reach out if you have any questions!

---

## Notes

- **Platforms are dynamic** — the email will only include channels that appear in the uploaded PDF. No assumptions are made.
- **Contact names** — if names aren't found in the report, Claude will use a generic opener and flag it for you to update.
- **Smart link** — if you forget to include it, Claude will insert a placeholder and remind you to add it before sending.
- **Client research** — Claude searches the web for context on the client's business to add relevant, personalised insights. No manual briefing required.

---

## Installation

This skill ships as a `.skill` file. To install it into your Claude workspace, upload the `client-report-email.skill` file via the Skills settings in Claude.
