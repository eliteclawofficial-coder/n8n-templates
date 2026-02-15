# ⚠️ Error Monitoring & Notification System

**Purpose:** Centralized error handling for all N8N workflows - notifies client + team when any workflow fails.

---

## 🎯 How It Works

**Error Trigger** → **Format Details** → **Rate Limit** → **Check Severity** → **Notify**

### Flow:
1. **Error Trigger** catches errors from ANY workflow in the instance
2. **Format Error Details** extracts workflow name, node, error message, timestamp
3. **Rate Limit** prevents spam (max 1 notification per 30 seconds)
4. **Check Severity** classifies errors:
   - **HIGH:** Payment failures, booking issues, critical errors
   - **MEDIUM:** Standard failures
   - **LOW:** Warnings, timeouts
5. **Notifications:**
   - **HIGH severity:** Client gets EMAIL + SMS, Team gets EMAIL + Slack
   - **LOW/MEDIUM:** Client gets EMAIL only, Team gets EMAIL + Slack
   - **Optional:** Log to Airtable for error tracking

---

## 📋 Setup Checklist

### 1. Import Workflow
- Download: `/data/.openclaw/workspace/error-monitoring-workflow.json`
- Import to N8N instance (Settings → Import from File)
- Workflow name: "⚠️ Error Monitoring & Notifications"

### 2. Configure Credentials

**Required:**
- [ ] SMTP account (for email notifications)
  - Client notifications: `notifications@elitesystems.ai`
  - Team notifications: `errors@elitesystems.ai`
  
**For HIGH Severity Errors:**
- [ ] Twilio API (for SMS to client)
  - From number: Configure in Twilio node
  - To number: Set via `clientPhone` variable

**Optional:**
- [ ] Slack API (team channel notifications)
- [ ] Airtable API (error logging/tracking)

### 3. Set Client Contact Info

Edit the "Format Error Details" node, add these variables:

```javascript
// Add to the return statement:
clientEmail: 'client@example.com',  // Replace with actual client email
clientPhone: '+1234567890',         // Replace with actual client phone
teamSlackChannel: '#errors',        // Your team Slack channel
```

### 4. Customize Severity Rules

Edit the "Format Error Details" node to adjust severity classification:

```javascript
// Current logic:
if (errorMessage.toLowerCase().includes('payment') ||
    errorMessage.toLowerCase().includes('booking')) {
  severity = 'HIGH';
}

// Add your own keywords:
if (errorMessage.toLowerCase().includes('inventory') ||
    errorMessage.toLowerCase().includes('checkout')) {
  severity = 'HIGH';
}
```

### 5. Test the Workflow

**Option A: Trigger a test error**
1. Create a simple workflow with intentional error
2. Run it
3. Verify notifications are sent

**Option B: Use N8N's test feature**
1. Click "Execute Workflow" in error monitoring workflow
2. Manually inject test error data
3. Verify format and notifications

---

## 🔧 Customization Options

### Change Notification Channels

**Remove SMS notifications:**
- Delete the "Notify Client (SMS)" node
- Disconnect from Check Severity node

**Add Discord/Teams:**
- Add Discord/Teams node after Check Severity
- Connect to both branches (HIGH and LOW/MED)

### Adjust Rate Limiting

**Current:** 30 seconds between notifications

**To change:**
- Edit "Rate Limit" node
- Adjust "seconds" interval (e.g., 60 for 1 minute)

### Error Logging

**Enable Airtable logging:**
1. Create Airtable base with "Errors" table
2. Columns: Timestamp, Workflow, Node, Severity, Error, Execution ID
3. Configure Airtable credentials
4. Update base/table IDs in "Log to Airtable" node

**Alternative: Google Sheets**
- Replace Airtable node with Google Sheets node
- Same columns, append row on each error

---

## 📧 Notification Examples

### Client Email (HIGH Severity)
```
Subject: ⚠️ HIGH: Booking Workflow - Payment Processing

ERROR ALERT

Severity: HIGH
Workflow: Customer Booking Flow
Failed Node: Stripe Payment (n8n-nodes-base.stripe)
Time: 2026-02-15T03:30:00.000Z
Execution ID: 12345

Error Details:
Payment failed: Card declined

Check N8N execution logs for full details: Execution 12345
```

### Client SMS (HIGH Severity)
```
ERROR ALERT

Workflow: Customer Booking Flow
Node: Stripe Payment (n8n-nodes-base.stripe)
Severity: HIGH
Time: 2026-02-15T03:30:00.000Z

Error: Payment failed: Card declined

Execution ID: 12345
```

### Team Email (All Severity)
```
Subject: ⚠️ MEDIUM: Email Campaign - Send Email

[Same as client email, but includes full stack trace]

Full Stack Trace:
Error: SMTP connection failed...
  at SMTPConnection.connect (/node_modules/...)
  ...
```

---

## 🎯 Best Practices

### For Client E-commerce/Booking System:

**HIGH severity keywords:**
- payment, checkout, cart, order
- booking, reservation, appointment
- inventory, stock, fulfillment
- refund, cancellation

**MEDIUM severity keywords:**
- email, notification, reminder
- sync, update, webhook
- customer, contact

**LOW severity keywords:**
- timeout, rate limit, retry
- warning, cache, temporary

### Notification Strategy:

**Client:**
- HIGH: Email + SMS (immediate action needed)
- MEDIUM/LOW: Email only (FYI, can wait)

**Team:**
- ALL: Email + Slack (full visibility)
- HIGH: Include stack trace (debugging)

### Rate Limiting:

**Why 30 seconds?**
- Prevents notification spam if multiple workflows fail
- Batches rapid errors into single alert
- Reduces noise for team

**When to increase:**
- High-volume workflows (many executions per minute)
- Non-critical systems (can wait longer between alerts)

**When to decrease:**
- Critical payment flows (need instant notification)
- Low-volume systems (errors are rare, need immediate attention)

---

## 🚨 Troubleshooting

### Not receiving notifications?

**Check:**
1. Error Trigger is enabled (active = true)
2. SMTP credentials are correct
3. Client email/phone variables are set
4. Workflow is active (not paused)

### Getting too many notifications?

**Solutions:**
1. Increase rate limit (30s → 60s or 120s)
2. Adjust severity classification (fewer HIGH alerts)
3. Add error filtering (ignore specific error types)

### Missing error details?

**Verify:**
- Error Trigger has access to execution data
- Format Error Details node is extracting correctly
- Check execution logs for raw error data

---

## 📊 Monitoring & Optimization

### Track Error Patterns

**Enable Airtable logging to:**
- Identify recurring errors
- Track error frequency by workflow
- Measure MTTR (mean time to resolution)
- Prioritize workflow improvements

### Weekly Review Checklist

- [ ] Review error logs (Airtable/Sheets)
- [ ] Identify top 3 failing workflows
- [ ] Fix root causes (not just symptoms)
- [ ] Update severity rules if needed
- [ ] Check notification delivery rate

---

## 🔐 Security Notes

**Sensitive Data:**
- Error messages may contain customer data
- Stack traces may reveal API keys/secrets
- Be careful with notification channels

**Best Practices:**
- Don't log full request/response bodies
- Sanitize error messages before sending
- Use separate email accounts (not production)
- Restrict Slack channel access (team only)

---

## ✅ Deployment Checklist

Before going live:

- [ ] Workflow imported to production instance
- [ ] SMTP credentials configured
- [ ] Twilio credentials configured (if using SMS)
- [ ] Client email/phone variables set
- [ ] Severity rules customized for use case
- [ ] Test error triggered successfully
- [ ] Notifications received (client + team)
- [ ] Rate limiting verified
- [ ] Optional logging enabled (Airtable/Sheets)
- [ ] Team trained on notification format
- [ ] Escalation process documented

---

## 📝 Template Variables

Replace these in the workflow:

| Variable | Example | Where to Change |
|----------|---------|-----------------|
| `clientEmail` | `client@example.com` | Format Error Details node |
| `clientPhone` | `+1234567890` | Format Error Details node |
| `teamSlackChannel` | `#errors` | Format Error Details node |
| `fromEmail` (client) | `notifications@elitesystems.ai` | Email nodes |
| `fromEmail` (team) | `errors@elitesystems.ai` | Team email node |
| `toEmail` (team) | `team@elitesystems.ai` | Team email node |

---

## 🎉 You're Done!

Error monitoring is now active across ALL workflows in this N8N instance.

**What happens next:**
- Any workflow error triggers this system
- Client gets notified (email or email+SMS depending on severity)
- Team gets full error details for debugging
- Errors are logged for pattern analysis
- You can sleep easy knowing nothing breaks silently

**Need help?** Check execution logs in N8N or contact Elite Systems team.

---

**Created:** 2026-02-15  
**Version:** 1.0  
**Author:** Claw (Elite Systems AI)
