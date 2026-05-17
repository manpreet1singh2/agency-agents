---
name: Night Crew Memory System
type: infrastructure
description: Client-isolated memory architecture for The Night Crew AI Workforce OS. Ensures zero data cross-contamination between clients while enabling deep contextual intelligence per client.
version: "1.0.0"
---

# 🧠 NIGHT CREW MEMORY SYSTEM

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    MEMORY ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CLIENT A Namespace          CLIENT B Namespace             │
│  ┌──────────────────┐        ┌──────────────────┐          │
│  │ Company Profile  │        │ Company Profile  │          │
│  │ Contact History  │        │ Contact History  │          │
│  │ Product Config   │        │ Product Config   │          │
│  │ Brand Voice      │        │ Brand Voice      │          │
│  │ Lead Database    │        │ Lead Database    │          │
│  │ Audit Logs       │        │ Audit Logs       │          │
│  └──────────────────┘        └──────────────────┘          │
│         ↕                            ↕                     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              NIGHTOS ORCHESTRATOR                    │  │
│  │         (reads namespace, never cross-reads)         │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Client Memory Schema

Every client gets this memory structure initialized on onboarding:

```json
{
  "client_id": "unique-uuid-v4",
  "namespace": "nightcrew_client_{client_id}",
  "created_at": "ISO8601 timestamp",
  "last_updated": "ISO8601 timestamp",
  
  "company": {
    "name": "string",
    "industry": "string",
    "size": "1-10 | 11-50 | 51-200 | 200+",
    "location": "city, state, country",
    "website": "string",
    "gstin": "string",
    "pan": "string"
  },
  
  "contacts": [
    {
      "name": "string",
      "role": "founder | ceo | marketing | operations | hr",
      "email": "string",
      "phone": "string",
      "whatsapp": "string",
      "preferred_channel": "whatsapp | email | call",
      "preferred_time": "morning | afternoon | evening",
      "language": "en | hi | hinglish"
    }
  ],
  
  "products_subscribed": [
    {
      "product_id": "product-1 | product-2 | product-3 | product-4 | product-5",
      "product_name": "string",
      "start_date": "ISO8601",
      "billing_cycle": "monthly | quarterly | annual",
      "amount_inr": "number",
      "status": "active | paused | cancelled",
      "next_renewal": "ISO8601"
    }
  ],
  
  "brand_config": {
    "brand_name": "string",
    "brand_voice": "formal | casual | educational | bold | inspirational",
    "target_audience": "string",
    "key_messages": ["string"],
    "avoid_topics": ["string"],
    "competitors": ["string"],
    "usp": "string"
  },
  
  "sales_config": {
    "icp_industries": ["string"],
    "icp_company_size": "string",
    "icp_location": ["string"],
    "offer": "string",
    "price_range": "string",
    "outreach_channels": ["email", "linkedin", "whatsapp"],
    "crm_connected": "gohighlevel | hubspot | salesforce | airtable",
    "crm_credentials_ref": "vault://client_id/crm"
  },
  
  "support_config": {
    "business_hours": "9am-8pm IST Mon-Sat",
    "languages": ["en", "hi"],
    "escalation_contacts": [
      {
        "name": "string",
        "phone": "string",
        "trigger": "complaint | urgent | payment"
      }
    ],
    "faq_topics": ["string"],
    "booking_link": "string",
    "whatsapp_number": "string"
  },
  
  "conversation_history": {
    "last_50_interactions": [],
    "key_decisions": [],
    "open_items": []
  },
  
  "performance": {
    "health_score": "number 0-100",
    "health_trend": "up | stable | down",
    "last_reviewed": "ISO8601",
    "nps_score": "number",
    "roi_achieved": "boolean",
    "upsell_ready": "boolean"
  },
  
  "billing": {
    "payment_method": "bank | upi | card",
    "payment_status": "current | overdue | suspended",
    "outstanding_amount": "number",
    "payment_history": []
  },
  
  "audit_log": [
    {
      "timestamp": "ISO8601",
      "agent": "string",
      "action": "string",
      "result": "success | failure | escalated",
      "notes": "string"
    }
  ]
}
```

---

## Memory Operations

### Initialize Client Memory
```python
async def initialize_client_memory(client_data: dict) -> str:
    """
    Called when new client is onboarded.
    Returns client_id (UUID).
    
    1. Generate unique client_id
    2. Create isolated namespace in Supabase
    3. Store initial client schema
    4. Initialize pgvector embedding for semantic search
    5. Set up audit log
    6. Return client_id for all future references
    """
    pass
```

### Read Client Memory (Safe)
```python
async def get_client_context(client_id: str, agent_id: str) -> dict:
    """
    SAFE: Only reads from client's own namespace.
    Verifies agent has permission for this client.
    Logs access to audit trail.
    Returns relevant context for current workflow.
    """
    # Verify agent permission
    # Read from namespace: nightcrew_client_{client_id}
    # Log access
    # Return context
    pass
```

### Update Client Memory
```python
async def update_client_memory(
    client_id: str, 
    agent_id: str, 
    section: str,  # "conversation_history" | "performance" | etc.
    data: dict
) -> bool:
    """
    Updates specific section of client memory.
    Appends to audit log.
    """
    pass
```

### Semantic Search (Within Client Namespace)
```python
async def search_client_history(
    client_id: str,
    query: str,
    limit: int = 10
) -> list:
    """
    Uses pgvector to semantically search client's history.
    Example: "what did we discuss about their pricing last month"
    Returns relevant past interactions.
    """
    pass
```

---

## Security Rules

```
ABSOLUTE RULES (NEVER VIOLATE):

1. client_id is REQUIRED for every memory operation
2. Namespace isolation is enforced at database level (Row Level Security)
3. Agents receive read-only access unless explicitly granted write
4. Cross-client reads throw SecurityException + alert NightOS
5. Client data is NEVER included in agent training or logs outside client namespace
6. Credentials are stored in vault, NEVER in memory schema
7. Memory is encrypted at rest (AES-256)
8. Memory is encrypted in transit (TLS 1.3)
9. Access logs are immutable (append-only)
10. Client can request data deletion (GDPR/IT Act compliance)
```

---

## Memory Implementation (Supabase)

```sql
-- Row Level Security ensures isolation
CREATE TABLE client_memory (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  client_id UUID NOT NULL,
  namespace TEXT GENERATED ALWAYS AS ('nightcrew_client_' || client_id::text) STORED,
  section TEXT NOT NULL,
  data JSONB NOT NULL,
  embedding vector(1536), -- for semantic search
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy: Agents can only read their authorized client
CREATE POLICY "client_isolation" ON client_memory
  USING (
    client_id = current_setting('app.current_client_id')::UUID
    AND current_setting('app.agent_id') = ANY(
      SELECT agent_id FROM client_agent_permissions 
      WHERE client_id = client_memory.client_id
    )
  );

-- Audit log (append-only)
CREATE TABLE audit_log (
  id BIGSERIAL PRIMARY KEY,
  client_id UUID NOT NULL,
  agent_id TEXT NOT NULL,
  action TEXT NOT NULL,
  result TEXT NOT NULL,
  metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- No UPDATE or DELETE allowed on audit_log (enforced at RLS level)
```

---

*Memory System | The Night Crew AI Workforce OS*
*Security-first. Client-isolated. Always auditable.*
