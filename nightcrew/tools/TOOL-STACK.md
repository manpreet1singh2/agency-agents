---
name: Night Crew Tool Stack
type: infrastructure
description: Complete tool stack and integration configuration for The Night Crew AI Workforce OS. Production-ready connection guide.
version: "1.0.0"
---

# 🛠️ NIGHT CREW TOOL STACK

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    THE NIGHT CREW TECH STACK                        │
├─────────────┬───────────────┬───────────────┬───────────────────────┤
│   FRONTEND  │   BACKEND     │   AI LAYER    │   INTEGRATIONS        │
├─────────────┼───────────────┼───────────────┼───────────────────────┤
│ Next.js     │ FastAPI       │ Claude API    │ WhatsApp Business API │
│ Tailwind    │ Node.js       │ OpenAI GPT-4  │ GoHighLevel CRM       │
│ Shadcn UI   │ Supabase      │ LangGraph     │ Instantly (email)     │
│ Framer      │ Redis         │ CrewAI        │ Vapi (voice AI)       │
│ Motion      │ Railway       │ Pinecone      │ Calendly              │
│             │               │ LangSmith     │ Apollo                │
│             │               │               │ Tally / Zoho Books    │
└─────────────┴───────────────┴───────────────┴───────────────────────┘
```

---

## Tool Categories

### 1. AI Models

```yaml
primary:
  claude:
    model: "claude-sonnet-4-20250514"
    use_case: "Content, support responses, strategy, orchestration"
    api_key_env: "ANTHROPIC_API_KEY"
    
  openai:
    model: "gpt-4.1"
    use_case: "Backup, specific tasks where needed"
    api_key_env: "OPENAI_API_KEY"
    
  perplexity:
    model: "sonar-pro"
    use_case: "Real-time research and trend monitoring"
    api_key_env: "PERPLEXITY_API_KEY"

speech:
  elevenlabs:
    use_case: "AI voiceover for reels and video content"
    api_key_env: "ELEVENLABS_API_KEY"
    
voice_ai:
  vapi:
    use_case: "Inbound/outbound voice calls for support clients"
    api_key_env: "VAPI_API_KEY"
    phone_number_env: "VAPI_PHONE_NUMBER"
    
  bland_ai:
    use_case: "Outbound AI cold calls for sales clients"
    api_key_env: "BLAND_API_KEY"
```

### 2. Sales & Lead Gen Stack

```yaml
lead_scraping:
  apollo:
    use_case: "B2B lead database + email finder + enrichment"
    api_key_env: "APOLLO_API_KEY"
    rate_limit: "50 exports/day (basic)"
    
  phantombuster:
    use_case: "LinkedIn automation (profile visits, connection requests)"
    api_key_env: "PHANTOMBUSTER_API_KEY"
    
  google_maps:
    use_case: "Local business leads (restaurants, clinics, real estate)"
    api_key_env: "GOOGLE_MAPS_API_KEY"

email_outreach:
  instantly:
    use_case: "Cold email sequences with warm-up included"
    api_key_env: "INSTANTLY_API_KEY"
    sending_domains: "configure per client"
    daily_limit: 50  # Per domain, scale with warm-up
    
crm:
  gohighlevel:
    use_case: "Primary CRM + pipeline + automation"
    api_key_env: "GHL_API_KEY"
    location_id_env: "GHL_LOCATION_ID"
    
  airtable:
    use_case: "Reporting, ops tracking, backup CRM"
    api_key_env: "AIRTABLE_API_KEY"
    
booking:
  calendly:
    use_case: "Appointment booking and calendar management"
    api_key_env: "CALENDLY_API_KEY"
    webhook_url: "/api/webhooks/calendly"
```

### 3. Communication Stack

```yaml
whatsapp:
  meta_business_api:
    use_case: "WhatsApp Business API for client support systems"
    access_token_env: "WHATSAPP_ACCESS_TOKEN"
    phone_number_id_env: "WHATSAPP_PHONE_NUMBER_ID"
    webhook_verify_token_env: "WHATSAPP_WEBHOOK_VERIFY_TOKEN"
    
  manychat:
    use_case: "Instagram DM automation + WhatsApp flows"
    api_key_env: "MANYCHAT_API_KEY"
    
sms:
  twilio:
    use_case: "SMS fallback + WhatsApp (secondary)"
    account_sid_env: "TWILIO_ACCOUNT_SID"
    auth_token_env: "TWILIO_AUTH_TOKEN"
    phone_number_env: "TWILIO_PHONE_NUMBER"
    
email:
  sendgrid:
    use_case: "Transactional emails (Night Crew's own)"
    api_key_env: "SENDGRID_API_KEY"
    
  mailchimp:
    use_case: "Client newsletters and email marketing"
    api_key_env: "MAILCHIMP_API_KEY"
```

### 4. Content Stack

```yaml
social_scheduling:
  buffer:
    use_case: "LinkedIn, Instagram, Twitter scheduling"
    access_token_env: "BUFFER_ACCESS_TOKEN"
    
research:
  perplexity:
    api_key_env: "PERPLEXITY_API_KEY"
    
  semrush:
    use_case: "SEO keyword research + competitor analysis"
    api_key_env: "SEMRUSH_API_KEY"
    
  buzzsumo:
    use_case: "Viral content analysis"
    api_key_env: "BUZZSUMO_API_KEY"
    
design:
  canva_api:
    use_case: "Automated graphics generation"
    api_key_env: "CANVA_API_KEY"
    
video:
  runway:
    use_case: "AI video generation for reels"
    api_key_env: "RUNWAY_API_KEY"
```

### 5. Operations Stack

```yaml
accounting:
  zoho_books:
    use_case: "Invoice management, GST filing, P&L"
    api_key_env: "ZOHO_BOOKS_API_KEY"
    organization_id_env: "ZOHO_ORG_ID"
    
  razorpay:
    use_case: "Payment processing (INR, UPI, cards)"
    key_id_env: "RAZORPAY_KEY_ID"
    key_secret_env: "RAZORPAY_KEY_SECRET"
    webhook_secret_env: "RAZORPAY_WEBHOOK_SECRET"
    
hr:
  keka:
    use_case: "Payroll, attendance, HRMS (Indian market)"
    api_key_env: "KEKA_API_KEY"
```

### 6. Infrastructure & AI Framework

```yaml
database:
  supabase:
    use_case: "Primary database + auth + realtime + pgvector memory"
    url_env: "SUPABASE_URL"
    service_key_env: "SUPABASE_SERVICE_KEY"
    anon_key_env: "SUPABASE_ANON_KEY"
    
  redis:
    use_case: "Queue management, caching, rate limiting"
    url_env: "REDIS_URL"

ai_framework:
  langgraph:
    use_case: "Complex multi-step agent orchestration"
    
  langsmith:
    use_case: "Agent observability + debugging + performance"
    api_key_env: "LANGCHAIN_API_KEY"
    project_env: "LANGCHAIN_PROJECT"
    
  pinecone:
    use_case: "Vector database for semantic memory"
    api_key_env: "PINECONE_API_KEY"
    environment_env: "PINECONE_ENVIRONMENT"
    
workflow_automation:
  n8n:
    use_case: "Visual workflow automation (non-code ops)"
    self_hosted: true  # Host on Railway
    url_env: "N8N_URL"
    api_key_env: "N8N_API_KEY"

hosting:
  vercel:
    use_case: "Next.js frontend (thenightcrew.club)"
    
  railway:
    use_case: "Backend services, N8N, FastAPI"
    
  aws:
    use_case: "S3 for file storage, future scaling"
    region: "ap-south-1"  # Mumbai for Indian clients

monitoring:
  posthog:
    use_case: "Product analytics + session recording"
    api_key_env: "POSTHOG_API_KEY"
    
  sentry:
    use_case: "Error tracking + alerting"
    dsn_env: "SENTRY_DSN"
    
  langsmith:
    use_case: "AI agent observability"
```

---

## Environment Variables Template (.env)

```bash
# Night Crew AI Workforce OS — Environment Variables
# Copy to .env.local and fill in values
# NEVER commit this file to git

# =====================
# AI MODELS
# =====================
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
PERPLEXITY_API_KEY=
ELEVENLABS_API_KEY=
VAPI_API_KEY=
VAPI_PHONE_NUMBER=
BLAND_API_KEY=

# =====================
# DATABASE
# =====================
SUPABASE_URL=
SUPABASE_SERVICE_KEY=
SUPABASE_ANON_KEY=
REDIS_URL=
PINECONE_API_KEY=
PINECONE_ENVIRONMENT=

# =====================
# SALES STACK
# =====================
APOLLO_API_KEY=
PHANTOMBUSTER_API_KEY=
GOOGLE_MAPS_API_KEY=
INSTANTLY_API_KEY=
GHL_API_KEY=
GHL_LOCATION_ID=
AIRTABLE_API_KEY=
CALENDLY_API_KEY=

# =====================
# COMMUNICATION
# =====================
WHATSAPP_ACCESS_TOKEN=
WHATSAPP_PHONE_NUMBER_ID=
WHATSAPP_WEBHOOK_VERIFY_TOKEN=
MANYCHAT_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
SENDGRID_API_KEY=
MAILCHIMP_API_KEY=

# =====================
# CONTENT
# =====================
BUFFER_ACCESS_TOKEN=
SEMRUSH_API_KEY=
BUZZSUMO_API_KEY=
CANVA_API_KEY=
RUNWAY_API_KEY=

# =====================
# OPERATIONS
# =====================
ZOHO_BOOKS_API_KEY=
ZOHO_ORG_ID=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
KEKA_API_KEY=

# =====================
# MONITORING
# =====================
LANGCHAIN_API_KEY=
LANGCHAIN_PROJECT=nightcrew-production
POSTHOG_API_KEY=
SENTRY_DSN=
N8N_URL=
N8N_API_KEY=

# =====================
# NIGHT CREW CONFIG
# =====================
NIGHTCREW_ENV=production
NIGHTCREW_MASTER_KEY=  # Generate with: openssl rand -hex 32
JWT_SECRET=  # Generate with: openssl rand -hex 32
ENCRYPTION_KEY=  # AES-256 key for client data
```

---

## Required Credentials from You

To deploy this system for a client, you need:

```
CLIENT TECH CHECKLIST:
□ WhatsApp Business Account (Meta Business Manager)
□ Phone number for WhatsApp (dedicated, not personal)
□ GoHighLevel account (or provide CRM API key)
□ Domain for email outreach (separate from main domain)
□ Calendly account
□ Google Business Profile (for local businesses)
□ Logo + brand guidelines
□ Approved FAQ/responses list
□ Escalation phone numbers
□ Billing method (Razorpay/UPI/bank)
```

---

*Tool Stack | The Night Crew AI Workforce OS*
*All tools tested in Indian market conditions.*
