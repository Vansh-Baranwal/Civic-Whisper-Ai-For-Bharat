# Civic Whisper — AI Voice Access to Government Services

## Overview

Civic Whisper is a voice-first AI civic access platform that helps Indian citizens navigate government services using only a missed call and natural language conversation. The system is designed for users without smartphones, internet access, or literacy, enabling inclusive access to public services through AI-powered voice interaction and district-aware guidance.

## Problem Statement

Millions of citizens face barriers in accessing government services because many lack smartphones or internet access, civic procedures vary by district, and traditional IVR systems require rigid menu navigation and knowledge of official terminology. Civic Whisper addresses these challenges through conversational AI that understands natural language and provides contextual, step-by-step assistance.

## Hackathon MVP Scope

### Implemented Features

- Missed call detection and automated callback using Amazon Connect  
- Voice interaction in Hindi and English using Amazon Lex  
- AI-driven intent recognition using AWS Bedrock  
- District-specific guidance using a Neptune knowledge graph  
- Session tracking and basic outcome feedback using DynamoDB  

### Demo Scenarios

- Ration card application guidance  
- Water supply complaint filing  
- Birth certificate request guidance  
- Ambiguous request clarification  
- Multi-intent request handling  

### MVP Coverage

- 2–3 sample districts with curated civic data  
- 5–7 common civic services  
- Hindi and English language support  
- Basic urgency classification (emergency vs. normal)

## Non-Goals (Hackathon)

The following items are intentionally outside MVP scope:

- Full multilingual support beyond Hindi and English  
- Nationwide district coverage  
- Advanced disaster response automation  
- SMS fallback notifications  
- Production-scale load handling (10,000+ concurrent calls)  
- Advanced analytics dashboards  
- Fully automated learning pipelines

## Demo User Journey

1. User gives a missed call to the service number  
2. System disconnects within 2 seconds (no charge)  
3. Automated callback is initiated  
4. User selects language (Hindi or English)  
5. User describes their problem naturally  
6. AI extracts intent and retrieves district context  
7. System delivers step-by-step voice guidance  
8. Optional follow-up collects outcome feedback

## AWS Architecture

User Call  
↓  
Amazon Connect (Telephony)  
↓  
Amazon Lex (Voice Conversation)  
↓  
AWS Lambda (Business Logic)  
↓  
AWS Bedrock (AI Reasoning) + Neptune (Knowledge Graph) + DynamoDB (Sessions)

## Technology Stack

- Amazon Connect — Telephony and callback orchestration  
- Amazon Lex — Speech recognition and conversational flow  
- AWS Bedrock — Generative AI reasoning and intent extraction  
- Amazon Neptune — District-level civic knowledge graph  
- DynamoDB — Session storage and outcome tracking  
- AWS Lambda — Business logic and orchestration  
- EventBridge — Event-driven workflows

## Why AI (Not Rule-Based IVR)

Traditional IVR systems rely on fixed keywords and menu trees, which fail in real civic scenarios where users speak naturally and often describe multiple issues at once. AI enables:

- Understanding colloquial and ambiguous language  
- Handling multi-intent requests  
- Generating district-specific contextual guidance  
- Supporting natural conversation instead of rigid menus  
- Learning from outcome feedback to improve recommendations

Without AI, the system would behave like a static IVR. With AI, it becomes an adaptive civic assistant.

## Repository Structure

requirements.md — Functional requirements generated through Kiro  
design.md — Architecture and system design document  
README.md — Project overview and quick understanding guide

## Future Vision

- Support for additional Indian languages  
- Expanded district coverage  
- Enhanced emergency response capabilities  
- Production-grade scalability and monitoring

## Team

Team Name: Algo Hack </br>
Team Members: Vansh Baranwal, Poorvik A, Harshit Raj, Nitish Kumar Sah
