# 📊 Lead Generation & AI Report Workflow

An automated lead generation pipeline that scrapes prospects daily, scores them with AI, pushes them to your CRM, and sends a formatted report to your team.

---

## 🔄 Workflow Overview

```
Schedule Trigger (9AM Daily)
        ↓
Apollo.io — Scrape Leads (by title/industry)
        ↓
Format Lead Data
        ↓
OpenAI — Qualify & Score Each Lead (1–10)
        ↓
Merge Lead + AI Score
   ↙         ↓         ↘
Google     HubSpot    Generate
Sheets      CRM        Report
                      ↙       ↘
                  Email       Slack
                  Team        Channel
```

---

## ⚙️ Tools & Nodes Used

| Tool | Purpose |
|------|---------|
| **Apollo.io API** | Scrape leads by job title, company, location |
| **OpenAI (GPT-4o-mini)** | Score and qualify each lead 1–10 |
| **Google Sheets** | Store all leads with scores |
| **HubSpot** | Push qualified leads to CRM |
| **Email (SMTP)** | Send daily report to team |
| **Slack** | Post report summary to channel |

---

## 🚀 How to Import

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Upload `workflow.json`
4. Add your credentials (see below)
5. Activate the workflow

---

## 🔑 Credentials Required

| Credential | Where to Get It |
|-----------|----------------|
| Apollo.io API Key | [apollo.io/settings](https://app.apollo.io/#/settings/integrations/api) |
| OpenAI API Key | [platform.openai.com](https://platform.openai.com/api-keys) |
| Google Sheets OAuth | n8n built-in Google OAuth |
| HubSpot API | [HubSpot Private App](https://developers.hubspot.com/docs/api/private-apps) |
| SMTP | Your email provider settings |
| Slack OAuth | [api.slack.com/apps](https://api.slack.com/apps) |

---

## 📝 Configuration

Before running, replace these placeholders in the workflow:

```
YOUR_APOLLO_API_KEY     → Your Apollo.io API key
YOUR_GOOGLE_SHEET_ID    → Google Sheet ID from the URL
YOUR_SLACK_CHANNEL_ID   → Slack channel ID (right-click channel → Copy ID)
your@email.com          → Sender email address
team@yourcompany.com    → Recipient email address
```

---


## 🔧 Customization Tips

- **Change lead filters**: Edit the `person_titles` array in the Apollo node to target different roles
- **Swap CRM**: Replace the HubSpot node with Salesforce, Pipedrive, or Airtable
- **Change schedule**: Edit the cron expression `0 9 * * 1-5` (currently weekdays at 9AM)
- **Add email outreach**: Connect an SMTP or Instantly.ai node after the scoring step

---

**Built with:** n8n • Apollo.io • OpenAI • Google Sheets • HubSpot • Slack
