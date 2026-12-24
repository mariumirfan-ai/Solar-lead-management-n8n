# Solar Lead Management System (n8n)

An AI-powered lead management system made of 7 connected n8n workflows. It captures leads from WhatsApp, Facebook Lead Ads and phone calls, sends each one to the right outlet, and makes sure nobody forgets to follow up.

## The problem
A solar company with several outlets receives enquiries on WhatsApp, Facebook and phone calls. Leads get lost between channels, managers forget to follow up, and the owner cannot see what is happening at each outlet.

## The solution
Every lead goes into one Google Sheet, is assigned to an outlet manager automatically, and is tracked until it is won or lost.

## Structure
```mermaid
flowchart LR
    A["WhatsApp AI agent"] --> D["Save and Route Lead"]
    B["Facebook Lead Ads"] --> D
    C["Call log form"] --> D
    D --> E[("Google Sheets")]
    D --> F["Alert outlet manager"]
    F --> G["Lead update form"]
    G --> E
    G --> H["Won deal alert to CEO"]
    E --> I["Follow-up and Reminder"]
    E --> J["Complete Day Report to CEO"]
```

| # | Workflow | What it does |
|---|---|---|
| 1 | WhatsApp Lead Agent | Chats with the customer in English, Urdu or Roman Urdu, collects 5 details and saves the lead |
| 2 | Save & Route Lead | Shared sub-workflow: matches the city to an outlet, saves the lead and alerts the manager |
| 3 | Call Log Form | Staff log phone enquiries in a simple form |
| 4 | Facebook Lead Ads | Receives new leads from a Facebook lead form |
| 5 | Update Lead | Manager updates the status and quotation; the CEO is alerted when a deal is won |
| 6 | Follow-up & Reminder | Reminds the manager, then alerts the CEO, when a lead has no update |
| 7 | Complete Day Report to CEO | Sends new leads, open pipeline, won value and conversion rate to the CEO on WhatsApp |

## Workflow screenshots
### 1. WhatsApp Lead Agent
![1. WhatsApp Lead Agent](1-whatsapp-lead-agent.png)

### 2. Save & Route Lead
![2. Save & Route Lead](2-save-and-route-lead.png)

### 3. Call Log Form
![3. Call Log Form](3-call-log-form.png)

### 4. Facebook Lead Ads
![4. Facebook Lead Ads](4-facebook-lead-ads.png)

### 5. Update Lead
![5. Update Lead](5-update-lead.png)

### 6. Follow-up & Reminder
![6. Follow-up & Reminder](6-follow-up-reminder.png)

### 7. Complete Day Report to CEO
![7. Complete Day Report to CEO](7-day-report-to-ceo.png)

## Integrations
- **WhatsApp Business Cloud API:** customer chat, manager alerts and reports
- **Facebook Lead Ads:** new lead trigger
- **Google Sheets:** Leads, Outlets and Activity Log tabs
- **OpenRouter:** language model for the AI agent
- **n8n Forms:** call logging and lead updates

## Example: how one lead moves through the system
1. A customer in Multan sends a WhatsApp message
2. The AI agent asks for name, city, type of place, need and monthly bill, one question at a time
3. The lead is matched to the Multan outlet and saved with a lead ID
4. The outlet manager gets a WhatsApp alert with the customer's details and an update link
5. The manager updates the status through the form, and every change is logged
6. If there is no update for 24 hours the manager is reminded; after 48 hours the CEO is alerted

## Design choices
- **One shared sub-workflow** for all channels, so routing rules are changed in one place
- **Fallback outlet** for cities without a branch, so no lead is dropped
- **AI agent never quotes prices**; it leaves quotations to the outlet team
- **Activity log** keeps a history of every status change

## Status
Demo system built with sample data. Alert timings are configurable and are shortened to minutes for live demos. For production, WhatsApp messages sent outside the 24-hour window need approved message templates.

The workflow files are not published here. I'm happy to walk through them live.

## Author
**Marium Irfan**, AI Automation Specialist

[Connect with me on LinkedIn](https://www.linkedin.com/in/marium-irfan/)
