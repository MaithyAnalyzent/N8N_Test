# ✅ Quick Start Checklist

## Before You Begin
- [ ] Have an n8n instance running (cloud or self-hosted)
- [ ] Have a LinkedIn account (ideally a secondary one for testing)
- [ ] Budget for API costs (~$10-50/month depending on usage)

---

## Step 1: Import Workflows (5 min)

- [ ] Import `linkedin-sdr-workflow-local-config.json` into n8n
- [ ] Import `linkedin-reply-listener-workflow.json` into n8n
- [ ] Rename workflows if needed (right-click → Rename)

---

## Step 2: Edit Local Configuration (10 min)

Open **Main Workflow** → Find node **"Code: Local Config"** (Node 2) → Edit:

### Add Your Influencers
```javascript
"influencers": [
  {
    "linkedinUrl": "https://linkedin.com/in/PASTE-HERE",
    "name": "Influencer Name"
  }
]
```

**Where to find influencers:**
- Industry thought leaders with 10K+ followers
- People who post regularly (2-3x/week)
- Posts get 50+ likes and comments
- Relevant to your target market

### Add Your Keywords
```javascript
"keywords": [
  "looking for a [YOUR SERVICE]",
  "recommendations for",
  "anyone know a good",
  "seeking a",
  "need help with"
]
```

### Define Your Personas
```javascript
"personas": [
  {
    "role": "CMO",  // Job title you're targeting
    "industries": ["SaaS", "Technology"],  // Industries
    "companySize": "50-500",  // Employee count
    "intentSignals": ["budget", "hiring", "looking for"]
  }
]
```

### Customize Message Templates
```javascript
"templates": {
  "connection_request": "Hi {{firstName}}, ...",
  "direct_message": "Hey {{firstName}}, ..."
}
```

**Tips:**
- Keep connection requests under 300 characters
- Direct messages can be up to 500 characters
- Use variables: `{{firstName}}`, `{{lastName}}`, `{{influencerName}}`

---

## Step 3: Set Up API Credentials (15 min)

### Required: Apify (LinkedIn Scraping)
- [ ] Sign up at https://apify.com (has free tier)
- [ ] Copy API token from Settings → Integrations
- [ ] In n8n: Credentials → New → **Apify API**
- [ ] Paste token and save

### Required: OpenRouter (AI/LLM)
- [ ] Sign up at https://openrouter.ai
- [ ] Add $5-10 credit to your account
- [ ] Copy API key from Account → Keys
- [ ] In n8n: Credentials → New → **Header Auth**
  - Name: `OpenRouter API`
  - Header Name: `Authorization`
  - Header Value: `Bearer YOUR_KEY_HERE`
- [ ] Save credential

### Optional: HubSpot (CRM)
- [ ] In HubSpot: Settings → Integrations → Private Apps → Create app
- [ ] Add scopes: `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.objects.notes.write`
- [ ] Copy token
- [ ] In n8n: Credentials → New → **HubSpot API**
- [ ] Paste token
- [ ] **Skip if you don't use HubSpot** (disable HubSpot nodes)

### Optional: Slack (Notifications)
- [ ] Create app at https://api.slack.com/apps
- [ ] Add Bot Token Scopes: `chat:write`, `chat:write.public`
- [ ] Install to workspace
- [ ] In n8n: Credentials → New → **Slack OAuth2**
- [ ] Complete OAuth
- [ ] Update channel IDs in Slack nodes
- [ ] **Skip if you don't use Slack** (disable Slack nodes)

---

## Step 4: Assign Credentials to Nodes (5 min)

### Main Workflow
- [ ] Node 5: **HTTP: Apify - Scrape LinkedIn Posts** → Apify API credential
- [ ] Node 11: **HTTP: OpenRouter - Qualify Lead** → OpenRouter credential (Header Auth)
- [ ] Node 16: **HTTP: Apify - Full LinkedIn Profile** → Apify API credential
- [ ] Node 17: **HTTP: Apify - Get 365-Day Posts** → Apify API credential
- [ ] Node 19: **HTTP: OpenRouter - Extract Hooks** → OpenRouter credential
- [ ] Node 23: **HTTP: OpenRouter - Generate Message** → OpenRouter credential
- [ ] Node 28: **HTTP: HubSpot - Create Contact** → HubSpot credential
- [ ] Node 29: **Slack: Notify New Outreach** → Slack credential
- [ ] Node 32: **Slack: Daily Summary** → Slack credential

### Reply Listener Workflow
- [ ] Node 4: **HTTP: HubSpot - Search Contact** → HubSpot credential
- [ ] Node 6: **HTTP: HubSpot - Update Contact** → HubSpot credential
- [ ] Node 7: **HTTP: HubSpot - Create Contact** → HubSpot credential
- [ ] Node 8: **HTTP: HubSpot - Add Note** → HubSpot credential
- [ ] Node 9: **Slack: Alert Reply Received** → Slack credential

---

## Step 5: Configure Environment Variables (2 min)

In n8n: Settings → Environments → Add:

```
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxx
APP_URL=https://n8n.io
```

---

## Step 6: Test Run (10 min)

### Test Main Workflow
- [ ] Set `maxNewConnectionsPerDay: 2` in local config
- [ ] Add only 1-2 test influencers
- [ ] Click **"Execute Workflow"** button (don't activate yet)
- [ ] Watch nodes turn green as they execute
- [ ] Check for any red (error) nodes
- [ ] Review output: Were leads found? Messages generated?

### Common First-Run Issues

**❌ "Cannot read property 'posts' of undefined"**
- Apify returned no data
- Solution: Check influencer URL is correct and public

**❌ "OpenRouter authentication failed"**
- API key incorrect or expired
- Solution: Regenerate key, update credential

**❌ "No leads found"**
- Keywords don't match any posts
- Solution: Try broader keywords or different influencer

**✅ Success looks like:**
- Green nodes throughout workflow
- Leads discovered in node outputs
- AI-generated messages visible
- HubSpot contacts created (if configured)

---

## Step 7: Review & Refine (15 min)

After successful test:

- [ ] Review 5-10 generated messages for quality
  - Are they personalized?
  - Do they sound natural?
  - Would YOU respond to them?

- [ ] Check qualification accuracy
  - Look at qualified leads
  - Do they match your personas?
  - Adjust personas if needed

- [ ] Verify data in HubSpot/CRM
  - Contacts created correctly?
  - Data fields populated?
  - LinkedIn URLs saved?

- [ ] Update templates if needed
  - Make more specific to your offer
  - Adjust tone (more casual/formal)
  - A/B test different approaches

---

## Step 8: Production Launch (When Ready)

### Week 1: Conservative Start
- [ ] Set `maxNewConnectionsPerDay: 5`
- [ ] Use 3-5 high-quality influencers
- [ ] Schedule: Run once daily (not hourly)
- [ ] Monitor every execution
- [ ] Track reply rate (expect 5-15%)

### Week 2-3: Scale Gradually
- [ ] Increase to `maxNewConnectionsPerDay: 10`
- [ ] Add 5-10 more influencers
- [ ] Schedule: Run 2x daily or hourly
- [ ] Continue monitoring
- [ ] Adjust based on results

### Week 4+: Full Scale
- [ ] Increase to `maxNewConnectionsPerDay: 20` (max recommended)
- [ ] 15-20 influencers total
- [ ] Optimize keywords based on conversion
- [ ] Refine message templates
- [ ] Consider A/B testing

---

## 🚨 Safety Checklist

Before activating:

- [ ] Daily limit is set (never exceed 20/day)
- [ ] Using test account first (not main LinkedIn)
- [ ] Have reviewed all generated messages
- [ ] Understand LinkedIn automation risks
- [ ] Have backup plan if account restricted
- [ ] Monitoring budget/API costs

---

## 📊 Success Metrics to Track

### Week 1
- Leads discovered: _____
- Leads qualified: _____
- Messages sent: _____
- Replies received: _____ (track manually)

### Goals
- **Discovery rate:** 10-50 leads/day (depends on influencers)
- **Qualification rate:** 20-40% (leads that match personas)
- **Reply rate:** 5-15% (industry benchmark)
- **Meeting rate:** 20-30% of replies (ultimate goal)

---

## 🆘 If Something Goes Wrong

### LinkedIn Account Restricted
- Stop all automation immediately
- Wait 2-4 weeks before resuming
- Start slower next time (5/day max)
- Consider using secondary account

### High Costs
- Check OpenRouter usage dashboard
- Verify Apify compute units
- Reduce `maxPosts` in Apify nodes
- Use gpt-4o-mini instead of gpt-4o

### Low Reply Rates (<3%)
- Review message quality (too salesy?)
- Check personas (targeting too broad?)
- Test different templates
- Improve personalization hooks

### No Leads Found
- Verify influencers post regularly
- Check keywords match post topics
- Try different influencers
- Broaden keyword list

---

## ✅ Final Checks Before Launch

- [ ] Read SETUP_GUIDE.md thoroughly
- [ ] Tested workflow end-to-end
- [ ] All credentials configured
- [ ] Local config customized for your business
- [ ] Daily limits set appropriately
- [ ] Monitoring plan in place
- [ ] Budget allocated for API costs
- [ ] Backup LinkedIn account ready (optional)
- [ ] Team trained on handling replies

---

## 🎯 Next Steps After Launch

1. **Day 1-3:** Monitor every single execution, check all messages
2. **Week 1:** Daily review of results, quick adjustments
3. **Week 2:** Analyze reply patterns, optimize templates
4. **Week 3-4:** Scale up gradually, add more influencers
5. **Month 2:** Consider advanced features (A/B testing, multi-channel)

---

## 📞 Need Help?

1. **Error messages:** Check execution logs in n8n
2. **Setup issues:** Review SETUP_GUIDE.md
3. **Strategy questions:** Join n8n community Discord
4. **Technical bugs:** Post in n8n community forum

---

**You're ready to launch! 🚀**

Start small, monitor closely, and scale gradually. Good luck with your LinkedIn outreach!
