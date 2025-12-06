# LinkedIn AI SDR Workflow - Setup Guide (Local Config)

## 📋 Overview

This package contains two n8n workflows for automated LinkedIn personal brand outreach:

1. **Main Workflow** (`linkedin-sdr-workflow-local-config.json`) - Discovers, qualifies, and messages prospects
2. **Reply Listener** (`linkedin-reply-listener-workflow.json`) - Handles LinkedIn reply notifications

### Key Changes from Original Design

✅ **Local Configuration** - No backend API required, config stored directly in workflow
✅ **Local Limit Tracking** - Uses n8n's workflow static data instead of external database
✅ **Mock Nodes** - Placeholder nodes for services you need to integrate later
✅ **Simplified Setup** - Faster to get started, easier to test

---

## 🚀 Quick Start

### Step 1: Import Workflows into n8n

1. Open your n8n instance
2. Go to **Workflows** → Click **"+"** → **Import from File**
3. Upload `linkedin-sdr-workflow-local-config.json`
4. Repeat for `linkedin-reply-listener-workflow.json`

### Step 2: Configure Your Local Settings

Open the **Main Workflow** and find the **"Code: Local Config"** node (Node 2).

Edit this section with your influencers, keywords, and personas:

```javascript
const config = {
  "influencers": [
    {
      "linkedinUrl": "https://linkedin.com/in/YOUR-INFLUENCER-1",
      "name": "Influencer Name",
      "niche": "Marketing"
    }
    // Add more influencers here
  ],

  "keywords": [
    "looking for a marketing agency",
    "need help with",
    "recommendations for"
    // Add your intent keywords
  ],

  "personas": [
    {
      "role": "CMO",
      "industries": ["SaaS", "Technology"],
      "companySize": "50-500",
      "intentSignals": ["budget", "hiring"]
    }
    // Add your customer personas
  ],

  "templates": {
    "connection_request": "Hi {{firstName}}...",
    "direct_message": "Hey {{firstName}}..."
  },

  "tone": "professional and friendly",

  "limits": {
    "maxNewConnectionsPerDay": 20  // Adjust based on your comfort level
  }
};
```

### Step 3: Set Up Required Credentials

#### A. Apify API (Required)
- Sign up at https://apify.com
- Get your API token from Settings → Integrations
- In n8n: **Credentials** → **New** → **Apify API**
- Paste your token

#### B. OpenRouter API (Required)
- Sign up at https://openrouter.ai
- Get API key from Account → Keys
- In n8n: **Credentials** → **New** → **Header Auth**
  - Name: `OpenRouter API`
  - Header Name: `Authorization`
  - Header Value: `Bearer YOUR_API_KEY`

#### C. HubSpot (Optional but Recommended)
- Go to HubSpot → Settings → Integrations → Private Apps
- Create new app with scopes: `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.objects.notes.write`
- In n8n: **Credentials** → **New** → **HubSpot API**
- Paste your token

#### D. Slack (Optional)
- Create Slack App at https://api.slack.com/apps
- Add Bot Token Scopes: `chat:write`, `chat:write.public`
- Install to workspace
- In n8n: **Credentials** → **New** → **Slack OAuth2**
- Complete OAuth flow

### Step 4: Set Environment Variables

In n8n Settings → Environment Variables, add:

```bash
OPENROUTER_API_KEY=sk-or-v1-xxxxx
APP_URL=https://n8n.io  # Optional, for OpenRouter tracking
```

### Step 5: Update Slack Channel IDs (If Using Slack)

Find these nodes and replace channel IDs:
- **Slack: Notify New Outreach** - Replace `C12345` with your channel ID
- **Slack: Daily Summary** - Replace `C67890` with your channel ID
- **Reply Listener → Slack: Alert Reply Received** - Replace `C99999` with your channel ID

**How to find Slack Channel ID:**
1. Right-click channel in Slack
2. View channel details
3. Scroll down to find Channel ID

---

## 🔧 What's Different from Full Implementation

### Nodes Using MOCK Data (Replace Later)

These nodes have placeholder implementations. The workflow will run, but you'll need to integrate real services:

#### 1. **Code: Mock Email & Phone Enrichment** (Node 15)
**Current:** Returns `null` for email/phone
**Replace with:**
- Hunter.io API
- Apollo.io API
- RocketReach API
- Clearbit API

```javascript
// Example Hunter.io integration
const response = await fetch(`https://api.hunter.io/v2/email-finder?domain=${domain}&first_name=${firstName}&last_name=${lastName}&api_key=${apiKey}`);
```

#### 2. **Code: Mock Company Enrichment** (Node 18)
**Current:** Extracts company name from headline only
**Replace with:**
- Clearbit Company API
- Crunchbase API
- LinkedIn Company pages via Apify

```javascript
// Example Clearbit integration
const response = await fetch(`https://company.clearbit.com/v2/companies/find?domain=${domain}`, {
  headers: { 'Authorization': `Bearer ${apiKey}` }
});
```

#### 3. **Code: Mock Check Connection Status** (Node 22)
**Current:** Always returns `not_connected`
**Replace with:**
- Phantombuster LinkedIn Network Booster
- Lemlist LinkedIn integration
- Expandi API
- Custom LinkedIn automation tool

```javascript
// Example Phantombuster integration
const response = await fetch(`https://api.phantombuster.com/api/v2/agents/get-output?id=${agentId}`, {
  headers: { 'X-Phantombuster-Key': apiKey }
});
```

#### 4. **Code: Mock LinkedIn Send Message** (Node 26)
**Current:** Only logs message, doesn't actually send
**Replace with:**
- Phantombuster LinkedIn Message Sender
- Lemlist LinkedIn campaigns
- Expandi
- Dripify
- Custom LinkedIn automation

```javascript
// Example Phantombuster integration
const response = await fetch('https://api.phantombuster.com/api/v2/agents/launch', {
  method: 'POST',
  headers: { 'X-Phantombuster-Key': apiKey },
  body: JSON.stringify({
    id: agentId,
    argument: {
      profileUrl: linkedinUrl,
      message: message
    }
  })
});
```

### Local Limit Tracking

**Node 9: Code: Get Today's Connection Count (Local)**
**Node 27: Code: Increment Daily Limit Counter (Local)**

These use n8n's built-in static data storage instead of external database:

```javascript
const staticData = this.getWorkflowStaticData('global');
// Stores data per workflow, persists across executions
// Automatically resets each day
```

**Limitations:**
- Data only available to this workflow instance
- If you run multiple n8n instances, counts aren't shared
- Limited to simple key-value storage

**For Production:** Replace with Redis, PostgreSQL, or external API for centralized tracking.

---

## 📊 Testing the Workflow

### Before Running Production

1. **Test Mode Setup:**
   - Set `maxNewConnectionsPerDay: 2` in config
   - Use 1-2 test influencers
   - Monitor execution carefully

2. **Manual Test:**
   - Click **"Execute Workflow"** button
   - Watch each node execute
   - Check for errors in red nodes

3. **Check Outputs:**
   - Verify leads are discovered
   - Check qualification scores make sense
   - Review generated messages for quality
   - Ensure HubSpot contacts are created

4. **Test Reply Webhook:**
   ```bash
   curl -X POST https://your-n8n.com/webhook/linkedin-reply \
     -H "Content-Type: application/json" \
     -d '{
       "replyId": "test123",
       "from": {
         "profileUrl": "https://linkedin.com/in/test-person",
         "name": "Test Person"
       },
       "message": "Thanks for reaching out!",
       "receivedAt": "2025-12-06T10:00:00Z"
     }'
   ```

### Common Issues & Solutions

#### ❌ "Apify API Error"
**Solution:** Check that Apify credential is configured correctly and has compute units available

#### ❌ "OpenRouter Authentication Failed"
**Solution:** Verify API key is correct and formatted as `Bearer sk-or-v1-...`

#### ❌ "HubSpot 404 Error"
**Solution:** Ensure custom properties exist in HubSpot or update property names in workflow

#### ❌ "No Leads Found"
**Solution:**
- Check influencer has recent posts
- Verify keywords match post content
- Ensure Apify returned post engagement data

#### ❌ "Qualification Always False"
**Solution:**
- Review personas - might be too restrictive
- Check LLM response in execution log
- Verify OpenRouter has credits

---

## 🎯 Customization Guide

### Adjusting Qualification Strictness

Edit the qualification prompt in **Node 11** to be more/less strict:

```javascript
// More strict (only 80+ scores qualify)
"qualified": score >= 80

// Less strict (accept 60+ scores)
"qualified": score >= 60
```

### Changing Message Tone

Update templates in local config:

```javascript
"templates": {
  "connection_request": "Hey {{firstName}}! 👋 Loved your take on...", // Casual
  "direct_message": "Good afternoon {{firstName}}, I hope this..." // Formal
}
```

Also update the `tone` setting:
```javascript
"tone": "casual and conversational"  // or "professional and formal"
```

### Adding More Influencers

Simply add to the array in local config:

```javascript
"influencers": [
  {
    "linkedinUrl": "https://linkedin.com/in/influencer-1",
    "name": "Person 1"
  },
  {
    "linkedinUrl": "https://linkedin.com/in/influencer-2",
    "name": "Person 2"
  },
  // Add as many as needed
]
```

**Recommendation:** Start with 5-10, scale to 20-50 over time.

### Changing Schedule Frequency

Edit **Node 1: Schedule: Run Hourly**:

- **Every 15 minutes:** `*/15 * * * *`
- **Every hour:** `0 * * * *` (current)
- **Every 6 hours:** `0 */6 * * *`
- **Daily at 9am:** `0 9 * * *`
- **Weekdays only at 9am:** `0 9 * * 1-5`

### Batch Size Optimization

Adjust these nodes based on your API rate limits:

**SplitInBatches: Process Influencers** (Node 4)
- Default: 5 influencers per batch
- Increase if Apify can handle more concurrent requests
- Decrease if hitting rate limits

**SplitInBatches: Process Leads** (Node 8)
- Default: 10 leads per batch
- Increase for faster processing
- Decrease if OpenRouter is rate limiting

---

## 📈 Production Deployment Checklist

### Week 1: Dry Run
- [ ] Set `maxNewConnectionsPerDay: 2`
- [ ] Use test LinkedIn account (not your main)
- [ ] Monitor all executions manually
- [ ] Spot-check message quality (review 100% of messages)
- [ ] Verify HubSpot data is correct

### Week 2: Pilot
- [ ] Increase to `maxNewConnectionsPerDay: 5`
- [ ] Use production LinkedIn account
- [ ] Monitor reply rates (benchmark: 5-15%)
- [ ] Collect feedback from sales team
- [ ] Adjust personas/keywords based on results

### Week 3-4: Scale
- [ ] Gradually increase to `maxNewConnectionsPerDay: 20`
- [ ] Add more influencers (10-20 total)
- [ ] Set up monitoring dashboard
- [ ] Document learnings and optimize

### Ongoing Maintenance
- [ ] Weekly review of qualification accuracy
- [ ] Monthly refresh of keywords/templates
- [ ] Quarterly review of personas
- [ ] Monitor LinkedIn policy changes

---

## 🔌 Recommended Service Integrations

### For Email/Phone Enrichment

| Service | Cost | Accuracy | Integration Difficulty |
|---------|------|----------|----------------------|
| **Hunter.io** | $49-$399/mo | High | Easy (REST API) |
| **Apollo.io** | $49-$149/mo | Very High | Easy (REST API) |
| **RocketReach** | $39-$249/mo | High | Easy (REST API) |
| **Clearbit** | $99+/mo | Very High | Easy (REST API) |

### For LinkedIn Automation

| Service | Cost | Features | Risk Level |
|---------|------|----------|-----------|
| **Phantombuster** | $30-$300/mo | Full automation | Medium |
| **Lemlist** | $59-$99/mo | Campaigns + CRM | Low-Medium |
| **Expandi** | $99/mo | Cloud-based | Low |
| **Dripify** | $39-$79/mo | Chrome extension | Medium |

**Note:** All LinkedIn automation carries some risk. Use conservatively and respect LinkedIn's terms.

---

## 💡 Tips & Best Practices

### LinkedIn Outreach
1. **Start slow:** 5-10 connections/day for first week
2. **Personalize templates:** Don't use the same message for everyone
3. **Quality > Quantity:** Better to send 10 great messages than 50 mediocre
4. **Monitor closely:** Watch for LinkedIn restrictions
5. **Respect limits:** Never exceed 100 connection requests/week

### Qualification
1. **Review samples:** Manually check first 20 qualifications
2. **Adjust personas:** If too many false positives, make stricter
3. **Track conversion:** Monitor qualified → replied rate
4. **A/B test:** Try different qualification prompts

### Message Quality
1. **Avoid spam triggers:** No all-caps, excessive punctuation
2. **Keep it short:** 2-3 sentences for connection requests
3. **Clear CTA:** Make it easy to respond
4. **Test templates:** Send to yourself first
5. **Iterate:** Update templates based on reply rates

### Cost Management
1. **Use gpt-4o-mini:** For most tasks, it's 10x cheaper than gpt-4o
2. **Limit enrichment:** Only enrich qualified leads
3. **Reduce post scraping:** Use `maxPosts: 10-20` instead of 50+
4. **Monitor usage:** Check OpenRouter and Apify dashboards weekly

---

## 📞 Support & Resources

### Documentation
- [n8n Documentation](https://docs.n8n.io)
- [Apify Documentation](https://docs.apify.com)
- [OpenRouter Documentation](https://openrouter.ai/docs)
- [HubSpot API Docs](https://developers.hubspot.com)

### Community
- [n8n Community Forum](https://community.n8n.io)
- [n8n Discord](https://discord.gg/n8n)

### Need Help?
1. Check execution logs in n8n for error details
2. Search n8n community for similar issues
3. Review this guide's troubleshooting section
4. Ask in n8n Discord #help channel

---

## 🔄 Future Enhancements

### Priority 1: Replace Mock Nodes
1. Integrate email enrichment API
2. Set up LinkedIn automation tool
3. Add company data enrichment

### Priority 2: Advanced Features
1. A/B testing for message templates
2. Reply sentiment analysis
3. Automatic follow-up sequences
4. Multi-channel outreach (email + LinkedIn)

### Priority 3: Analytics
1. Conversion tracking dashboard
2. ROI calculator
3. Message performance analytics
4. Lead source attribution

---

## ⚠️ Important Warnings

### LinkedIn Account Safety
- **Don't spam:** LinkedIn will restrict your account
- **Use limits:** Never exceed 20 connection requests/day
- **Warm up new accounts:** Start with 5/day for first month
- **Use main account carefully:** Consider testing on secondary account first

### Data Privacy
- **GDPR compliance:** Ensure you have legal basis for processing data
- **Store securely:** Don't expose API keys in workflow exports
- **Respect opt-outs:** Honor unsubscribe requests immediately

### Cost Control
- **Set budgets:** Monitor OpenRouter and Apify spending
- **Test small:** Always test with small batches first
- **Use limits:** The daily limit protects you from runaway costs

---

## 📄 License & Disclaimer

This workflow is provided as-is for educational and commercial use.

**Disclaimer:**
- Use of LinkedIn automation may violate LinkedIn's Terms of Service
- We are not responsible for account restrictions or bans
- Always comply with applicable laws (GDPR, CAN-SPAM, etc.)
- Use responsibly and ethically

---

**Happy prospecting! 🚀**

For questions or issues, refer to the troubleshooting section or n8n community forums.
