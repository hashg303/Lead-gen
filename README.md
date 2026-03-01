# n8n Lead Gen & Daily Outreach Workflow

## Overview

This workflow turns n8n into a lean lead generation and outbound system. It:

- Finds relevant companies and people that match your ICP  
- Enriches them with company context and work emails via Limadata
- Stores everything in Google Sheets as a simple source of truth  
- Runs a daily, AI‑assisted outreach loop that drafts personalized emails and updates status

The aim is to keep lead discovery and outreach predictable without adding a lot of operational overhead.

---

## What the Workflow Does

### 1. Lead Generation & Enrichment

Triggered from an **ICP form submission**, the workflow:

1. **Builds company filters**  
   Uses your ICP (industry, size, location, roles) to build filters for the prospecting layer.

2. **Prospects companies & people**  
   Calls company and employee endpoints to pull target accounts and key people inside them.  
   For each match, it captures:
   - Person: full name, LinkedIn URL, title, location  
   - Company: name, domain, industry, size, description, LinkedIn URL

3. **Merges and cleans data**  
   Company and person data are combined into a single lead record.  
   n8n normalises fields (names, domains, locations) so everything downstream is consistent.

4. **De‑duplicates against existing leads**  
   Reads the existing **Leads** Google Sheet and filters out any leads that already exist (e.g. by LinkedIn URL), so only net‑new records move forward.

5. **Enriches with work email**  
   Lead records are enriched with verified work emails, ensuring each profile is ready before moving downstream.

6. **Splits and writes to Sheets**  
   - Leads with emails are marked as ready for outreach  
   - Leads without emails can be handled separately  
   All leads are appended into the **Leads** sheet with columns like:  
   `Full Name, Email, Job Title, Company Name, Company Domain, Company Industry, companySize, companyDescription, location, Outreach Status, Outreach Date`.

---

### 2. Daily Outreach & Personalization

Triggered by a **Daily Outreach Schedule**, the workflow:

1. **Reads leads needing outreach**  
   Pulls from the **Leads** sheet only those rows that:
   - Have an email  
   - Have not been contacted yet (based on `Outreach Status`)

2. **Applies safety limits**  
   Skips already‑contacted records and caps the daily batch (e.g. 20 leads) so sending stays controlled and inbox‑safe.

3. **Runs a personalization loop**  
   For each lead in the batch, n8n sends their person and company context to **GPT-4.5** configured as an email writer.

4. **Generates personalized drafts**  
   The model uses role, company, and basic context from the sheet to produce short, tailored outreach emails.  
   These are turned into **email drafts** via your email provider so you can review or tweak before sending.

5. **Updates tracking in Sheets**  
   Once a draft is created, the workflow:
   - Sets an `Outreach Date` timestamp  
   - Updates `Outreach Status` and `Outreach Date` on the corresponding row in the **Leads** sheet  

This keeps the sheet as a simple, live log of who was contacted, when, and with what context.

---

## Key Components

- **n8n** – the orchestration layer for branching, merging, and scheduling  
- **Limadata** – used for prospecting (companies + people) and work‑email enrichment  
- **Google Sheets** – central storage for leads, status, and outreach history  
- **OpenAI API** – generates personalized outreach copy on a per‑lead basis

Together, these pieces give you a repeatable system: one loop continually fills the lead list with clean, enriched records, and another loop works through that list each day with controlled, personalized outreach.
