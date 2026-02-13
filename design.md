# Civic Whisper: AI-Powered Voice Access to Government Services

## 🎯 What We Built

Civic Whisper is a voice-first AI civic access system enabling Indian citizens to navigate government services through natural language conversations in their local language. The platform uses a missed call mechanism to eliminate cost barriers and provides intelligent, context-aware guidance tailored to district-specific realities.

## 📦 Hackathon Prototype Scope

### ✅ What's Implemented

**Core Voice Flow:**
- Missed call detection and automated callback (Amazon Connect)
- Multi-language voice interaction (Amazon Lex) - Hindi and English
- Natural language intent recognition (AWS Bedrock)
- Basic district knowledge graph (Neptune) - 2-3 sample districts
- Session management (DynamoDB)

**Key Scenarios Demonstrated:**
- Ration card application guidance
- Water supply complaint filing
- Birth certificate request
- Ambiguous intent clarification
- Multi-intent handling (2-3 intents)

**AI Capabilities:**
- Intent extraction from colloquial descriptions
- District-specific guidance generation
- Urgency classification (emergency vs. normal)
- Basic outcome feedback collection

### 🚀 Future Roadmap (Post-Hackathon)

- Full 10-language support (currently Hindi + English)
- Complete district coverage (currently 2-3 sample districts)
- Advanced emergency mode with real-time updates
- Comprehensive analytics dashboard
- SMS fallback and notification system
- Production-scale load handling (10,000+ concurrent calls)
- Advanced learning from outcome feedback patterns

## 🤖 Why AI? (Not Rule-Based IVR)

Traditional IVR systems fail for civic service navigation because:

1. **Ambiguity Resolution**: Citizens describe problems in countless ways ("my electricity is gone", "power cut since morning", "no light in house"). Rule-based systems require exact keywords. AI understands semantic meaning across variations.

2. **Context-Aware Reasoning**: Each district has unique procedures, informal rules, and local variations. Rule-based systems serve static scripts. AI synthesizes knowledge graph data with user context to generate tailored guidance.

3. **Multi-Intent Complexity**: Users often have interconnected needs ("I need a ration card but I don't have address proof"). Rule-based systems handle one request at a time. AI reasons about dependencies and provides integrated solutions.

4. **Natural Conversation**: Citizens shouldn't learn system commands or navigate phone trees. Rule-based IVR forces users into rigid menu structures. AI enables natural dialogue that meets users where they are.

5. **Continuous Learning**: Rule-based systems remain static. AI adapts recommendations based on outcome feedback, learning which guidance works in practice.

Without AI, this would be another frustrating IVR system. With AI, it becomes an intelligent civic companion.

## 💡 Design Principles

1. **Voice-First Architecture**: All interactions optimized for voice, not adapted from text
2. **Zero-Cost Access**: Missed call mechanism ensures no charges to users
3. **AI-Powered Understanding**: Generative AI for intent recognition, not rigid rule matching
4. **Context-Aware Reasoning**: District-specific knowledge drives personalized guidance
5. **Scalable and Resilient**: Cloud-native AWS architecture

## ⚙️ AWS Technology Stack

- **Amazon Connect**: Telephony with missed call handling and callback orchestration
- **Amazon Lex**: Conversational AI with multi-language ASR/TTS and dialog management
- **AWS Bedrock**: Foundation models (Claude) for generative reasoning
- **Neptune**: Graph database for district civic knowledge and relationships
- **DynamoDB**: Session storage with single-digit millisecond latency
- **EventBridge**: Event-driven orchestration for loose coupling
- **Lambda**: Business logic and integration layer

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         User (Phone Call)                        │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Amazon Connect (Telephony)                    │
│  • Missed Call Detection    • Callback Orchestration            │
│  • Call Routing             • Voice Input                       │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Amazon Lex (Conversation Engine)               │
│  • Speech Recognition       • Dialog Management                 │
│  • Language Detection       • Speech Synthesis                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│              AWS Lambda (Business Logic Layer)                   │
│  • Intent Fulfillment       • Session Management                │
│  • Context Enrichment       • Feedback Processing               │
└─────┬──────────────┬───────────────┬──────────────┬─────────────┘
      │              │               │              │
      ▼              ▼               ▼              ▼
┌──────────┐  ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Bedrock │  │ Neptune  │   │ DynamoDB │   │EventBridge│
│   (AI)   │  │  (Graph) │   │(Sessions)│   │  (Events) │
└──────────┘  └──────────┘   └──────────┘   └──────────┘
```

### 📞 User Journey (7 Steps)

1. **Missed Call** → System disconnects within 2 seconds (no charge)
2. **Callback** → Automated callback within 30 seconds
3. **Language Selection** → User chooses Hindi or English
4. **Problem Description** → User describes issue in natural language
5. **AI Processing** → Intent extraction + district context retrieval
6. **Guidance Delivery** → Step-by-step instructions via voice
7. **Feedback** → Optional follow-up to track outcome

## 🔧 Technical Components

### 1. Telephony Gateway (Amazon Connect)

**Responsibilities:**
- Detect missed calls and disconnect within 2 seconds
- Initiate automated callbacks with retry logic (3 attempts: 1m, 5m, 15m)
- Route calls to Lex bot based on language
- Handle call quality issues and reconnections

**Key Interface:**
```typescript
interface TelephonyGateway {
  onMissedCall(phoneNumber: string, timestamp: Date): CallbackRequest
  initiateCallback(request: CallbackRequest): CallbackResult
  onCallbackConnected(callId: string, phoneNumber: string): void
}
```

### 2. Conversation Engine (Amazon Lex)

**Responsibilities:**
- Speech-to-text conversion in Hindi and English
- Manage dialog state and conversation flow
- Synthesize natural-sounding speech responses
- Handle clarifications and multi-turn conversations

**Key Interface:**
```typescript
interface ConversationEngine {
  startSession(callId: string, phoneNumber: string): SessionContext
  processUtterance(sessionId: string, audioInput: AudioStream): IntentResult
  speak(sessionId: string, text: string, language: Language): AudioStream
}

interface IntentResult {
  intent: string
  confidence: number
  transcript: string
  needsClarification: boolean
}
```

### 3. AI Reasoning Engine (AWS Bedrock)

**Responsibilities:**
- Extract civic intent from natural language descriptions
- Resolve ambiguous and multi-intent requests
- Generate context-aware, district-specific guidance
- Classify urgency levels (emergency vs. normal)

**Key Interface:**
```typescript
interface AIReasoningEngine {
  extractIntent(
    transcript: string,
    language: Language,
    conversationHistory: Message[]
  ): IntentAnalysis
  
  generateGuidance(
    intent: Intent,
    districtContext: DistrictContext,
    userContext: UserContext
  ): GuidanceResponse
  
  classifyUrgency(transcript: string, intent: Intent): UrgencyLevel
}

interface GuidanceResponse {
  steps: GuidanceStep[]
  prerequisites: string[]
  warnings: string[]
  estimatedTime: string
  reasoning: string
}
```

**AI Configuration:**
- Model: Claude 3 Sonnet (balance of capability and cost)
- Temperature: 0.3 (consistent, focused responses)
- Max tokens: 1000
- Prompt includes civic domain knowledge and structured output format

### 4. Knowledge Graph (Neptune)

**Responsibilities:**
- Store district-specific civic information and relationships
- Provide fast relationship queries for guidance generation
- Track office hours, requirements, and success patterns

**Graph Schema:**
```typescript
// Node Types
interface DistrictNode {
  id: string
  name: string
  state: string
  languages: Language[]
}

interface ServiceNode {
  id: string
  name: string
  category: string
  formalName: string
  colloquialNames: string[]  // "bijli nahi hai", "power cut", etc.
}

interface OfficeNode {
  id: string
  name: string
  address: string
  phone: string
  hours: OfficeHours
}

interface ProcedureNode {
  id: string
  serviceName: string
  steps: string[]
  estimatedDuration: string
  successRate: number
}

// Relationships
// Service --REQUIRES--> Requirement
// Service --PROCESSED_AT--> Office
// Service --PREREQUISITE--> Service
```

**Key Queries:**
```typescript
interface KnowledgeGraph {
  getServiceRequirements(serviceId: string, districtId: string): Requirement[]
  findOffices(serviceId: string, districtId: string): Office[]
  getProcedure(serviceId: string, districtId: string): DetailedProcedure
  findServiceByDescription(description: string, districtId: string): Service[]
}
```

### 5. Session Store (DynamoDB)

**Responsibilities:**
- Persist user session state and conversation history
- Enable session continuity across multiple calls
- Store outcome feedback for learning

**Schema:**
```typescript
interface SessionRecord {
  phoneNumber: string  // Partition Key
  sessionId: string    // Sort Key
  startTime: Date
  status: 'active' | 'completed' | 'abandoned'
  language: Language
  intents: IntentRecord[]
  districtId: string
  conversationHistory: Message[]
  outcomeReported?: Outcome
  ttl: number  // Auto-delete after 90 days
}
```



## ✓ System Correctness Properties

*Formal guarantees about system behavior that hold across all executions. Foundation for property-based testing.*

### 📞 Telephony & Call Management

**Property 1: Missed call disconnection timing**
*For any* incoming missed call, the system disconnects within 2 seconds without charging the user.

**Property 2: Callback initiation timing**
*For any* missed call received, the system initiates an automated callback within 30 seconds.

**Property 3: Callback retry logic**
*For any* failed callback attempt, the system retries up to 3 times with exponential backoff (1 min, 5 min, 15 min).

### 🗣️ Language & Conversation

**Property 4: Language consistency**
*For any* conversation where a user has selected a language, all system prompts and guidance are in that selected language.

**Property 5: Low confidence language clarification**
*For any* speech input where language detection confidence is below 70%, the system asks the user to confirm or reselect their language.

### 🎯 Intent Recognition

**Property 6: Ambiguous intent clarification**
*For any* user description that is ambiguous, the system asks targeted clarifying questions to determine the intent.

**Property 7: Multi-intent identification**
*For any* user statement mentioning multiple problems, the system identifies all distinct intents and lists them for confirmation.

**Property 8: Colloquial to formal mapping**
*For any* colloquial problem description, the system correctly maps it to the appropriate formal service category.

### 🗺️ Context-Aware Guidance

**Property 9: Knowledge graph query on intent**
*For any* identified intent, the system queries the knowledge graph for district-specific procedures and requirements.

**Property 10: District-tailored guidance**
*For any* guidance provided, the instructions are tailored to the user's specific district context.

### 🚨 Urgency Classification

**Property 11: Emergency immediate response**
*For any* problem classified as emergency urgency, the system immediately provides critical contact numbers and survival information.

### 💾 Session Management

**Property 12: Session creation completeness**
*For any* new user session, the session record contains timestamp, phone number, language, and initial intent.



## 🛡️ Error Handling & Resilience

### Error Categories & Recovery

**1. Telephony Errors**
- Call connection failures → Retry with exponential backoff (3 attempts)
- Audio quality issues → Ask user to improve signal, offer callback
- Timeout → Wait 30s, prompt "Are you still there?", save session state

**2. Speech Recognition Errors**
- Low confidence (< 70%) → Ask user to repeat or rephrase
- Language detection failure → Default to Hindi, ask explicit selection
- Unsupported language → List supported languages, log request

**3. Intent Recognition Errors**
- Ambiguous intent → Generate 2-3 clarifying questions
- No intent match → Ask user to describe differently, provide examples
- Multi-intent overload (> 5) → Ask user to focus on most urgent

**4. Knowledge Graph Errors**
- Missing district data → Provide state-level fallback, collect user feedback
- Outdated information → Include "last updated" timestamp, recommend verification
- Query timeout (> 200ms) → Fall back to cached common queries

**5. AI Reasoning Errors**
- Generation timeout (> 5s) → Fall back to template-based guidance
- Hallucination detection → Cross-reference with knowledge graph, flag low-confidence
- Inappropriate content → Content filtering, fall back to verified templates

### 📊 Monitoring & Alerts

```typescript
interface ErrorLog {
  errorId: string
  timestamp: Date
  errorType: string
  severity: 'critical' | 'high' | 'medium' | 'low'
  component: string
  sessionId: string
  context: Record<string, any>
  resolution: string
}
```

**Alerting Thresholds:**
- Critical: > 5% of calls failing (immediate alert)
- High: > 10% intent recognition failures (15-min alert)
- Medium: > 20% knowledge graph misses (hourly alert)



## 🧪 Testing Strategy

### Comprehensive Testing Approach

The platform requires both unit testing and property-based testing:

- **Unit tests**: Verify specific examples, edge cases, and integration points
- **Property tests**: Verify universal properties across all inputs through randomization

### 🔄 Property-Based Testing

**Framework:** Hypothesis (Python) or fast-check (TypeScript)

**Configuration:**
- Minimum 100 iterations per property test
- Seed-based reproducibility for failed tests
- Timeout: 30 seconds per property test

**Example Property Test:**
```python
from hypothesis import given, strategies as st

# Property 7: Multi-intent identification
@given(
    transcript=st.text(min_size=10, max_size=500),
    num_intents=st.integers(min_value=2, max_value=5)
)
def test_multi_intent_identification(transcript, num_intents):
    """For any user statement mentioning multiple problems,
    the system identifies all distinct intents."""
    
    multi_intent_transcript = generate_multi_intent_transcript(num_intents)
    result = ai_reasoning_engine.extract_intent(
        transcript=multi_intent_transcript,
        language='hindi',
        conversation_history=[]
    )
    
    assert len(result.primary_intent) >= 1
    assert len(result.additional_intents) >= num_intents - 1
```

### ✅ Unit Testing

**Focus Areas:**
- Concrete examples demonstrating requirements
- Integration with AWS services (Connect, Lex, Bedrock, Neptune, DynamoDB)
- Error handling paths
- Specific edge cases

**Example Unit Test:**
```python
def test_emergency_mode_activation():
    """Test emergency mode correctly activates for a district."""
    district_id = "DL001"
    emergency_type = "flood"
    
    event_orchestrator.activate_emergency_mode(district_id, emergency_type)
    
    district_context = knowledge_graph.get_district_context(district_id)
    assert district_context.emergency_mode.active == True
    assert district_context.emergency_mode.emergency_type == "flood"

def test_hindi_greeting_on_connection():
    """Test initial greeting is in Hindi with language options."""
    call_id = "test-call-123"
    phone_number = "+919876543210"
    
    telephony_gateway.on_callback_connected(call_id, phone_number)
    
    session = conversation_engine.get_session(call_id)
    first_message = session.conversation_history[0]
    
    assert first_message.role == 'assistant'
    assert 'नमस्ते' in first_message.content  # Hindi greeting
```

### 🔗 Integration Testing

**End-to-End Scenario:**
```python
def test_complete_ration_card_flow():
    """Test complete flow from missed call to guidance."""
    phone_number = "+919876543210"
    
    # 1. Missed call
    telephony_gateway.on_missed_call(phone_number, datetime.now())
    
    # 2. Callback connects
    call_id = telephony_gateway.on_callback_connected(callback.call_id, phone_number)
    
    # 3. User selects Hindi
    conversation_engine.process_utterance(call_id, "Hindi")
    
    # 4. User describes problem
    result = conversation_engine.process_utterance(
        call_id,
        "Mujhe ration card chahiye"  # I need a ration card
    )
    
    # 5. Verify intent and guidance
    assert result.intent == 'ration_card_application'
    session = session_store.get_active_session(phone_number)
    assert session.intents[0].guidance_provided is not None
```

### ⚡ Performance Testing

- Simulate concurrent calls using load testing tools
- Measure response times: Conversation Engine < 3s, AI Reasoning < 5s, Knowledge Graph < 200ms
- Verify auto-scaling triggers correctly
- Test graceful degradation under load

