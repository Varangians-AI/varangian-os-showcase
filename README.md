# Varangian OS — an AI-native operating system for operators

**Intake → Memory → Accounting → Cockpit → Conversation.** Real-estate-first, domain-agnostic.

Most operators — property managers, hospitality, small multi-business owners — run on three broken things: messaging chaos across a dozen channels, bookkeeping that eats hours and still needs an accountant, and dashboards that are static islands disconnected from the work. Varangian OS ties them into one living system.

> This repo is an **architecture showcase** — structure and how the pieces fit, not the production code or any credentials/data.

## The four layers

### 1. Sift — the intake layer (the latent-context plane)
Ingests every communication channel through **Beeper (Matrix)** as the universal bridge — WhatsApp, iMessage, email, and the rest in one plane — and turns the firehose into structure: **people, commitments, signals, relationships** — a living operational + relational memory. The stickiness is compounding: the more it ingests, the more it knows, and the harder it is to leave. Built multi-operator from the start — each operator's chaos, unified. *(Upgrading now: Beeper as the unified intake.)*

### 2. Sakellarios — the accounting brain
Automated double-entry bookkeeping where **LLMs query tax law and pick the account codes**, run from your phone with one-tap approval. Two ledgers, one engine: Merit (Estonia) and Fortnox (Sweden). Every live posting passes a hard human-in-the-loop approval gate — nothing hits the books without a tap.

### 3. The Cockpit — the operator dashboard
A unified operations view — properties, tenants, economy, occupancy, leads — fed live by Sift (context) and Sakellarios (money). Aspan Properties runs on it as the live dogfood (incl. a bank-grade credit portal).

### 4. Hermes / Par — the conversational connective tissue
The agent layer that ties it together and puts the whole system **on your phone, through conversation** — plus autonomous "dreaming": background synthesis loops that surface what matters before you ask.

## How they operate together

```mermaid
flowchart TD
    CH["Comms channels<br/>(WhatsApp · email · ...)"] --> SIFT[Sift · intake layer]
    SIFT --> SPINE[(Sekreton spine<br/>Postgres + pgvector)]
    BANK["Bank / Revolut / Fortnox / Merit feeds"] --> SAKL[Sakellarios · accounting brain]
    SPINE --> COCKPIT[Operator Cockpit · dashboard]
    SAKL --> COCKPIT
    SPINE --> PAR[Hermes / Par · conversational agent]
    SAKL --> PAR
    COCKPIT --> PAR
    PAR --> PHONE["Operator's phone<br/>(conversation + dreaming)"]
```

Channels flow into Sift → Sift writes structured memory to the Sekreton spine → the Cockpit and Sakellarios read from it → Par makes the whole thing answerable from your phone.

## Why real-estate first — but anything
RE operators carry every flavor of the pain at once: multiple properties, tenants, contracts, money, and relentless comms. Solve it there and the same spine runs any multi-entity operation — agencies, hospitality groups, family holdings.

## Substrate
- **Sekreton** — canonical data spine (self-hosted Postgres + pgvector), per-venture mirrors.
- **Railway** — service deployments (engine, workers, approver, dashboards).
- **Next.js** — the cockpit + portals.
- **Model-routed LLMs** — Claude / MiniMax / Gemini, cheapest-capable per task, strongest model on the verification gate.

## Status
- **Live:** Aspan operator cockpit + Handelsbanken credit portal; Sakellarios pipeline (verified end-to-end); Sift intake.
- **Building:** deeper Sift ↔ cockpit wiring; Par "dreaming" + true persistent memory; multi-operator tenancy.

---
*Varangian · varangians.ai*
