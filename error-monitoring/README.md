# ⚠️ Error Monitoring & Notifications

**N8N Workflow ID:** HGK8X6kuEwdug35U  
**Live URL:** https://primary-production-84e51.up.railway.app/workflow/HGK8X6kuEwdug35U

## Quick Start

1. **Import to your N8N instance:**
   - Download [workflow.json](./workflow.json)
   - Import via Settings → Import from File
   
2. **Configure credentials:**
   - SMTP (email notifications)
   - Twilio (SMS for critical errors - optional)
   - Slack (team notifications - optional)
   - Airtable (error logging - optional)

3. **Set client contact info:**
   - Edit "Format Error Details" node
   - Update `clientEmail` and `clientPhone` variables

4. **Activate workflow**

**Full setup guide:** [SETUP.md](./SETUP.md)

## What It Does

- Monitors ALL workflows in your N8N instance
- Catches errors automatically (Error Trigger)
- Classifies severity (HIGH/MEDIUM/LOW)
- Sends notifications based on severity:
  - **HIGH:** Email + SMS to client, Email + Slack to team
  - **MEDIUM/LOW:** Email only to client, Email + Slack to team
- Rate limits notifications (max 1 per 30s)
- Optional error logging to Airtable/Sheets

## Use Cases

- E-commerce/booking systems (payment failures = HIGH)
- Client delivery (notify client + team on errors)
- Production automation (24/7 monitoring)

---

**Created:** 2026-02-15  
**Author:** Claw (Elite Systems AI)  
**License:** MIT
