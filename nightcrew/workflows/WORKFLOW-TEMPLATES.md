---
name: Night Crew Workflow Templates
type: workflows
description: Production-ready workflow templates for Night Crew's 3 core products. Copy, configure with client data, and deploy.
version: "1.0.0"
---

# 🔄 NIGHT CREW WORKFLOW TEMPLATES

## WORKFLOW 1 — AI Lead Generation System

**Product**: Product 1
**Revenue**: ₹50k setup + ₹30k–80k/month
**Runtime**: Daily automated execution

```yaml
workflow:
  name: "AI Lead Generation Pipeline"
  product_id: "product-1"
  trigger: "Daily 6 AM IST (automated)"
  
  phase_1_scraping:
    agent: sales-department-agent
    action: scrape_leads
    config:
      sources: ["apollo", "linkedin", "google_maps"]
      filters:
        industry: "{{client.icp_industries}}"
        location: "{{client.icp_location}}"
        company_size: "{{client.icp_company_size}}"
        signals: ["hiring", "funding", "expansion", "new_website"]
      volume: 200
      deduplicate: true
    output: raw_leads_list
    
  phase_2_qualification:
    agent: sales-department-agent
    action: qualify_leads
    input: raw_leads_list
    config:
      scoring_model: "nightcrew-icp-scorer-v1"
      tier_1_threshold: 7
      tier_2_threshold: 4
    output:
      tier_1: qualified_leads_tier1
      tier_2: qualified_leads_tier2
      discarded: leads_archive
    
  phase_3_research:
    agent: sales-department-agent
    action: research_leads
    input: qualified_leads_tier1
    config:
      research_depth: "deep"
      sources: ["linkedin", "company_news", "job_postings", "crunchbase"]
      output_format: "personalization_brief"
    output: researched_leads
    
  phase_4_outreach:
    agent: sales-department-agent
    action: generate_outreach
    input: researched_leads
    config:
      tone: "{{client.brand_voice}}"
      offer: "{{client.offer}}"
      usp: "{{client.usp}}"
      channels: "{{client.outreach_channels}}"
      personalization_level: "high"
    output: outreach_sequences
    
  phase_5_send:
    agent: sales-department-agent
    action: launch_sequences
    input: outreach_sequences
    config:
      tool: "instantly"
      daily_limit: 50  # Respect email warming limits
      sending_window: "9am-6pm IST Mon-Fri"
      tracking: true
    output: sequence_ids
    
  phase_6_crm_update:
    agent: sales-department-agent
    action: update_crm
    input: sequence_ids
    config:
      crm: "{{client.crm_connected}}"
      status: "outreach_started"
    output: crm_updated
    
  quality_gate:
    checks:
      - "reply_rate > 5%"  # Alert if below this
      - "bounce_rate < 3%"  # Pause if above this
      - "spam_complaints = 0"  # Kill switch
    on_fail: "pause_sequences + alert_client"
    
  reporting:
    frequency: "daily"
    channel: "whatsapp + email"
    template: "sales-daily-report"
```

---

## WORKFLOW 2 — AI WhatsApp Support System

**Product**: Product 2
**Revenue**: ₹30k–2L/month
**Runtime**: 24/7 always-on

```yaml
workflow:
  name: "AI WhatsApp Support System"
  product_id: "product-2"
  trigger: "inbound_message"
  mode: "always_on_24_7"
  
  step_1_receive:
    trigger: "WhatsApp message received"
    action: log_message
    config:
      log_to: "supabase"
      fields: ["sender", "message", "timestamp", "message_type"]
    
  step_2_classify:
    agent: support-department-agent
    action: classify_intent
    input: message
    config:
      model: "claude-sonnet-4-20250514"
      categories: [
        "appointment_request",
        "pricing_inquiry", 
        "complaint",
        "general_question",
        "order_status",
        "emergency",
        "unsubscribe",
        "other"
      ]
    output: classified_intent
    
  step_3_check_history:
    action: get_customer_context
    config:
      lookup_by: "phone_number"
      history_depth: 30  # days
      load_from: "supabase"
    output: customer_context
    
  step_4_generate_response:
    agent: support-department-agent
    action: generate_response
    input: [classified_intent, customer_context]
    config:
      language: "{{client.preferred_language}}"
      tone: "warm_professional"
      faq_library: "{{client.faq_topics}}"
      max_length: 300  # characters
      include_cta: true
    output: response_draft
    
  step_5_safety_check:
    action: validate_response
    input: response_draft
    checks:
      - "no_competitor_mentions"
      - "no_price_not_in_approved_list"
      - "no_medical_advice (for clinics)"
      - "brand_voice_compliant"
      - "language_appropriate"
    on_fail: "use_fallback_response"
    
  step_6_send:
    action: send_whatsapp
    input: validated_response
    config:
      tool: "whatsapp_business_api"
      delay: "0-30 seconds (humanize)"
      read_receipt: true
    
  step_7_escalation_check:
    trigger: "if classified_intent IN [complaint, emergency, complex]"
    action: escalate
    config:
      method: "whatsapp + call"
      contacts: "{{client.escalation_contacts}}"
      notification: "New escalation: {intent} from {customer_name}"
      
  step_8_log_complete:
    action: update_crm
    config:
      fields: [
        "conversation_summary",
        "resolution_status", 
        "customer_sentiment",
        "agent_used",
        "timestamp"
      ]
      
  step_9_followup_scheduler:
    trigger: "if interaction_type = appointment_inquiry AND no_booking_made"
    action: schedule_followup
    config:
      delay: "24 hours"
      message: "followup-template-soft"
```

---

## WORKFLOW 3 — AI Content Factory

**Product**: Product 3
**Revenue**: ₹40,000/month
**Runtime**: Monthly batch + weekly scheduling

```yaml
workflow:
  name: "AI Content Factory - Monthly Production"
  product_id: "product-3"
  trigger: "1st of each month, 8 AM IST"
  
  phase_1_research:
    agent: content-department-agent
    action: trend_research
    config:
      sources: ["perplexity", "buzzsumo", "google_trends", "linkedin_insights"]
      industry: "{{client.industry}}"
      keywords: "{{client.keywords}}"
      competitor_accounts: "{{client.competitors}}"
      lookback_days: 7
    output: trend_report
    
  phase_2_keyword_research:
    agent: content-department-agent
    action: keyword_research
    config:
      tool: "semrush"
      target_keywords: "{{client.seo_keywords}}"
      location: "India"
      language: "en"
      difficulty_max: 40
      volume_min: 100
    output: keyword_list
    
  phase_3_calendar:
    agent: content-department-agent
    action: create_content_calendar
    input: [trend_report, keyword_list]
    config:
      brand_voice: "{{client.brand_voice}}"
      content_mix:
        linkedin_posts: 16
        reel_scripts: 6
        seo_blogs: 4
        email_newsletters: 4
      goals: "{{client.content_goals}}"
    output: content_calendar
    
  phase_4_production:
    parallel_tasks:
    
      linkedin_posts:
        agent: content-department-agent
        action: write_linkedin_posts
        input: content_calendar.linkedin_slots
        config:
          formats: ["hook_post", "story_post", "list_post", "poll"]
          include_hashtags: true
          include_cta: true
          emojis: "minimal"
        output: linkedin_drafts
        
      reel_scripts:
        agent: content-department-agent
        action: write_reel_scripts
        input: content_calendar.reel_slots
        config:
          duration: "60-90 seconds"
          structure: "hook_problem_solution_result_cta"
          voiceover_style: "{{client.brand_voice}}"
          b_roll_suggestions: true
        output: reel_scripts
        
      seo_blogs:
        agent: content-department-agent
        action: write_seo_blogs
        input: [content_calendar.blog_slots, keyword_list]
        config:
          word_count: "1500-2500"
          structure: "intro_h2s_faq_cta"
          include_meta: true
          internal_linking: true
          india_context: true
        output: blog_drafts
        
      newsletters:
        agent: content-department-agent
        action: write_newsletters
        input: content_calendar.email_slots
        config:
          structure: "insight_news_case_study_cta"
          personalization: "first_name"
          subject_line_variants: 3
        output: newsletter_drafts
        
  phase_5_review:
    action: brand_compliance_check
    input: [linkedin_drafts, reel_scripts, blog_drafts, newsletter_drafts]
    checks:
      - "brand_voice_consistent"
      - "no_competitor_negativity"
      - "factual_claims_cited"
      - "cta_present"
      - "appropriate_for_audience"
    on_fail: "regenerate_specific_piece"
    output: approved_content
    
  phase_6_schedule:
    action: schedule_content
    input: approved_content
    config:
      linkedin_tool: "buffer"
      instagram_tool: "buffer"
      email_tool: "mailchimp"
      optimal_times:
        linkedin: "Tue-Thu 8-10am IST, 12-2pm IST"
        instagram: "Daily 7-9pm IST"
        email: "Tuesday 10am IST"
    output: scheduled_queue
    
  phase_7_deliver_to_client:
    action: send_content_pack
    config:
      format: "google_drive_folder"
      include: [
        "monthly_calendar.pdf",
        "all_linkedin_posts.doc",
        "all_reel_scripts.pdf",
        "all_blog_posts.doc",
        "all_newsletters.doc",
        "scheduling_report.pdf"
      ]
      notify: "whatsapp + email"
    
  phase_8_analytics:
    trigger: "End of each week"
    action: collect_analytics
    config:
      platforms: ["linkedin", "instagram", "google_analytics"]
      metrics: ["impressions", "engagement_rate", "clicks", "followers_gained"]
      compare_to: "previous_week"
    output: weekly_analytics_report
```

---

## Cross-Workflow: Escalation Protocol

```yaml
escalation_protocol:
  triggers:
    - "agent_failure_count >= 3"
    - "quality_gate_failed"
    - "client_complaint_detected"
    - "payment_failed"
    - "data_breach_suspected"
    - "compliance_violation"
    
  levels:
    level_1:
      action: "NightOS auto-retry"
      max_retries: 3
      
    level_2:
      action: "Alert Night Crew team on WhatsApp"
      contact: "+91 7302439310"
      message: "⚠️ ALERT: {workflow} for {client} needs attention. Issue: {issue}"
      
    level_3:
      action: "Pause workflow + call client"
      contact: "{{client.primary_contact.phone}}"
      
    level_4:
      action: "Full workflow shutdown + emergency protocol"
      notify: ["team", "client", "management"]
```

---

*Workflow Templates | The Night Crew AI Workforce OS*
*Configure once. Run forever.*
