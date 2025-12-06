# 🗺️ Workflow Architecture Map

## Main Workflow: LinkedIn Personal Brand Outreach

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW START                                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                    ┌─────────────────┐
                    │  Cron Trigger   │
                    │  (Every hour)   │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │  Local Config   │  ← EDIT THIS NODE
                    │  (Influencers,  │    - Add influencers
                    │   Keywords,     │    - Set keywords
                    │   Personas)     │    - Define personas
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Parse & Init    │
                    │ Workflow State  │
                    └────────┬────────┘
                             ↓
┌────────────────────────────────────────────────────────────────┐
│                   INFLUENCER PROCESSING LOOP                    │
│                    (Process 5 at a time)                        │
└────────────────────────────────────────────────────────────────┘
                             ↓
                    ┌─────────────────┐
                    │  Apify API      │  ← NEEDS CREDENTIAL
                    │  Scrape Posts   │    Fetches LinkedIn posts
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Filter Posts    │
                    │ by Keywords &   │
                    │ Extract Engagers│
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │  Has Leads?     │
                    └────┬────────┬───┘
                      YES│        │NO
                         ↓        └──→ Next Influencer
┌────────────────────────────────────────────────────────────────┐
│                     LEAD PROCESSING LOOP                        │
│                    (Process 10 at a time)                       │
└────────────────────────────────────────────────────────────────┘
                         ↓
                ┌────────────────────┐
                │ Check Daily Limit  │
                │ (Local Storage)    │
                └────────┬───────────┘
                         ↓
                ┌────────────────────┐
                │  Under Limit?      │
                └────┬───────────┬───┘
                  YES│           │NO
                     ↓           └──→ Exit Loop
            ┌────────────────┐
            │ OpenRouter LLM │  ← NEEDS CREDENTIAL
            │ Qualify Lead   │    Checks if lead matches persona
            └───────┬────────┘
                    ↓
            ┌────────────────┐
            │ Parse Result   │
            └───────┬────────┘
                    ↓
            ┌────────────────┐
            │  Qualified?    │
            └────┬───────┬───┘
              YES│       │NO
                 ↓       └──→ Next Lead
┌────────────────────────────────────────────────────────────────┐
│                    ENRICHMENT (PARALLEL)                        │
│              Run all 4 nodes at the same time                   │
└────────────────────────────────────────────────────────────────┘
                 ↓
      ┌──────────┴──────────┬──────────┬──────────┐
      ↓                     ↓          ↓          ↓
┌─────────┐         ┌──────────┐  ┌──────┐  ┌──────────┐
│ Email & │         │LinkedIn  │  │Posts │  │ Company  │
│ Phone   │         │Profile   │  │(365d)│  │ Data &   │
│(MOCK)   │         │(Apify)   │  │(Apify│  │ News     │
│         │         │          │  │)     │  │ (MOCK)   │
└────┬────┘         └────┬─────┘  └──┬───┘  └────┬─────┘
     │                   │           │           │
     └───────────┬───────┴───────────┴───────────┘
                 ↓
        ┌────────────────┐
        │ Merge All Data │
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ OpenRouter LLM │  Extract personalization hooks
        │ Extract Hooks  │  (mutual connections, themes, etc.)
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │  Parse Hooks   │
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Check LinkedIn │  ← MOCK (always returns "not connected")
        │ Connection     │    Replace with real LinkedIn API
        │ Status (MOCK)  │
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Set Message    │  connection_request vs direct_message
        │ Type           │
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ OpenRouter LLM │  Generate personalized message
        │ Generate Msg   │  Uses hooks + templates
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Parse Message  │  Validate length, apply fallback
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Send LinkedIn  │  ← MOCK (only logs message)
        │ Message (MOCK) │    Replace with Phantombuster/Lemlist
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Increment      │  Update daily counter
        │ Daily Limit    │  (local storage)
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ HubSpot CRM    │  ← NEEDS CREDENTIAL
        │ Create Contact │    Save lead to CRM
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Slack Notify   │  ← NEEDS CREDENTIAL (optional)
        │ New Outreach   │    Alert team
        └───────┬────────┘
                ↓
           Next Lead ──┘

┌────────────────────────────────────────────────────────────────┐
│                     WORKFLOW COMPLETION                         │
└────────────────────────────────────────────────────────────────┘
                ↓
        ┌────────────────┐
        │ Calculate      │  Count leads, qualified, sent, errors
        │ Stats          │
        └───────┬────────┘
                ↓
        ┌────────────────┐
        │ Slack Send     │  Daily summary to team
        │ Summary        │
        └───────┬────────┘
                ↓
              [END]
```

---

## Reply Listener Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                    WEBHOOK ENDPOINT                              │
│              POST /webhook/linkedin-reply                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                    ┌─────────────────┐
                    │ Webhook Trigger │
                    │ Receives reply  │
                    │ notification    │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Validate &      │  Check required fields
                    │ Parse Payload   │  Extract LinkedIn URL, message
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Valid Payload?  │
                    └────┬────────┬───┘
                      YES│        │NO
                         ↓        └──→ Respond 400 Error
                    ┌─────────────────┐
                    │ HubSpot Search  │  ← NEEDS CREDENTIAL
                    │ Find Contact    │    Search by LinkedIn URL
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Contact Exists? │
                    └────┬────────┬───┘
                      YES│        │NO
                         ↓        ↓
                ┌────────────┐  ┌────────────┐
                │  Update    │  │  Create    │
                │  Contact   │  │  Contact   │
                └──────┬─────┘  └─────┬──────┘
                       └────────┬─────┘
                                ↓
                       ┌────────────────┐
                       │ Add Note to    │  Log reply message
                       │ Contact        │  in HubSpot
                       └───────┬────────┘
                               ↓
                       ┌────────────────┐
                       │ Slack Alert    │  ← NEEDS CREDENTIAL
                       │ Team about     │    Notify sales team
                       │ Reply          │
                       └───────┬────────┘
                               ↓
                       ┌────────────────┐
                       │ Respond 200 OK │  Confirm success
                       └───────┬────────┘
                               ↓
                             [END]
```

---

## Node Reference Guide

### Legend
- **Green boxes** = Automated processing
- **Yellow boxes** = Decision points (IF nodes)
- **Red boxes** = External API calls
- **MOCK** = Placeholder - replace with real integration
- **← NEEDS CREDENTIAL** = Requires setup in n8n

---

## Critical Nodes to Configure

### Must Edit Before Running

| Node # | Node Name | What to Edit |
|--------|-----------|--------------|
| **2** | Code: Local Config | ✏️ Add influencers, keywords, personas |
| **5** | HTTP: Apify - Scrape LinkedIn Posts | 🔑 Add Apify credential |
| **11** | HTTP: OpenRouter - Qualify Lead | 🔑 Add OpenRouter credential |
| **16** | HTTP: Apify - Full LinkedIn Profile | 🔑 Add Apify credential |
| **17** | HTTP: Apify - Get 365-Day Posts | 🔑 Add Apify credential |
| **19** | HTTP: OpenRouter - Extract Hooks | 🔑 Add OpenRouter credential |
| **23** | HTTP: OpenRouter - Generate Message | 🔑 Add OpenRouter credential |
| **28** | HTTP: HubSpot - Create Contact | 🔑 Add HubSpot credential |
| **29** | Slack: Notify New Outreach | 🔑 Add Slack credential + channel ID |
| **32** | Slack: Daily Summary | 🔑 Add Slack credential + channel ID |

### Mock Nodes to Replace (Later)

| Node # | Node Name | Replace With |
|--------|-----------|--------------|
| **15** | Code: Mock Email & Phone Enrichment | Hunter.io, Apollo.io, RocketReach API |
| **18** | Code: Mock Company Enrichment | Clearbit, Crunchbase API |
| **22** | Code: Mock Check Connection Status | Phantombuster, Lemlist API |
| **26** | Code: Mock LinkedIn Send Message | Phantombuster, Lemlist, Expandi API |

---

## Data Flow Summary

```
Influencer LinkedIn URL
    ↓
[Scrape posts] → Posts with engagement
    ↓
[Filter by keywords] → Matching posts
    ↓
[Extract engagers] → Lead candidates
    ↓
[AI Qualification] → Qualified leads
    ↓
[Enrich data] → Full profile + posts + company
    ↓
[AI Extract hooks] → Personalization points
    ↓
[AI Generate message] → Personalized outreach
    ↓
[Send message] → LinkedIn connection/DM
    ↓
[Save to CRM] → HubSpot contact
    ↓
[Notify team] → Slack alert
```

---

## Key Configuration Points

### 1. Daily Limits (Local Storage)
- **Node 9:** Checks current count
- **Node 27:** Increments count
- **Storage:** n8n workflow static data
- **Reset:** Automatic at midnight

### 2. LLM Usage (3 calls per qualified lead)
- **Call 1:** Qualification (Node 11) - $0.0001
- **Call 2:** Hook extraction (Node 19) - $0.0002
- **Call 3:** Message generation (Node 23) - $0.001
- **Total:** ~$0.0013 per qualified lead

### 3. Apify Usage (4 calls per qualified lead)
- **Call 1:** Scrape influencer posts (Node 5)
- **Call 2:** Get full profile (Node 16)
- **Call 3:** Get 365-day posts (Node 17)
- **Cost:** Varies by Apify plan

---

## Execution Flow Times (Estimated)

```
Single Lead Processing:
├─ Qualification: 2-3 seconds
├─ Enrichment (parallel): 15-20 seconds
├─ Hook extraction: 3-4 seconds
├─ Message generation: 3-5 seconds
├─ Send + CRM update: 2-3 seconds
└─ Total: ~30-40 seconds per qualified lead

Full Workflow (10 influencers, 50 leads found, 15 qualified):
├─ Scrape influencers: 5-10 minutes
├─ Process leads: 8-12 minutes
└─ Total: 15-25 minutes
```

---

## Error Paths

### When Errors Occur

```
Apify Error → Skip influencer → Continue
    ↓
OpenRouter Error → Mark unqualified → Continue
    ↓
Enrichment Error → Use partial data → Continue
    ↓
HubSpot Error → Log to dead letter → Continue
    ↓
Slack Error → Silent fail → Continue
```

**Philosophy:** Keep workflow running even if individual steps fail

---

## Success Metrics by Node

| Stage | Metric | Expected Range |
|-------|--------|----------------|
| Scraping | Posts per influencer | 10-20 |
| Filtering | Matching posts | 20-40% of posts |
| Lead extraction | Engagers per post | 10-50 |
| Qualification | Qualified rate | 20-40% of leads |
| Enrichment | Data completeness | 60-80% |
| Message generation | Success rate | 95%+ |
| Sending | Delivery rate | 98%+ (mock) |
| CRM save | Success rate | 95%+ |

---

## Troubleshooting Map

```
No leads found?
├─ Check: Influencer posts exist? → Node 5 output
├─ Check: Keywords match? → Node 6 logic
└─ Solution: Adjust keywords or influencers

All leads unqualified?
├─ Check: Personas too strict? → Node 2 config
├─ Check: LLM responses → Node 13 output
└─ Solution: Broaden personas

Messages look generic?
├─ Check: Hooks extracted? → Node 20 output
├─ Check: Templates good? → Node 2 config
└─ Solution: Improve templates, add hooks

High costs?
├─ Check: Too many API calls? → Execution logs
├─ Check: Using expensive models? → Nodes 11, 19, 23
└─ Solution: Reduce batch sizes, use cheaper models
```

---

This map should help you visualize the entire workflow and understand where each piece fits!

**Key takeaway:** The workflow is a pipeline that progressively narrows down from many influencers → many posts → many leads → few qualified leads → personalized outreach.
