# Design Document: Sage Pharmaceutical Intelligence Platform

## Vision

Sage is a hackathon-ready pharmaceutical intelligence platform that orchestrates parallel multi-domain analysis to produce executive-ready strategic recommendations for drug repurposing and generic portfolio decisions. The platform synthesizes patent, clinical, market, and web intelligence signals into structured decision support with hard-block protection against critical barriers.

The platform addresses critical gaps in pharmaceutical portfolio management:
- **Siloed Research**: Intelligence scattered across domains
- **Subjective Comparison**: No systematic opportunity evaluation
- **Delayed Signals**: Competitive moves surface too late
- **Capital Risk**: Decisions made under uncertainty

By orchestrating parallel analysis across multiple intelligence domains, Sage reduces decision latency from weeks to minutes while maintaining executive-grade rigor.

### Key Design Principles

1. **Conclusion-First Presentation**: Strategic implications before technical details
2. **Parallel Execution**: All agents execute concurrently to minimize latency
3. **Hard-Block Dominance**: Critical barriers override composite scoring
4. **Executive Clarity**: 2-line summaries optimize for decision-maker consumption
5. **Landscape Monitoring**: Detect when competitive/regulatory conditions shift
6. **Hackathon-Ready**: Single FastAPI monolith, deployable in hours

## Core Architecture

### System Architecture (Hackathon Implementation)

```mermaid
graph TB
    UI[React Frontend<br/>Vite + Card Layout] --> API[FastAPI Backend<br/>main.py]
    
    API --> Orch[Orchestrator<br/>analysis.py]
    
    Orch --> LLM[LLM Orchestrator<br/>llm_orchestrator.py]
    
    LLM --> Patent[Patent Agent]
    LLM --> Clinical[Clinical Agent]
    LLM --> IQVIA[IQVIA Agent]
    LLM --> Web[Web Agent]
    
    Patent --> Scorer[Agent Scorer<br/>agent_scorer.py]
    Clinical --> Scorer
    IQVIA --> Scorer
    Web --> Scorer
    
    Scorer --> FTO[FTO Engine<br/>fto_decision_engine.py]
    Scorer --> Composite[Composite Scoring<br/>report_schema.py]
    
    Composite --> PDF[PDF Generator<br/>generate_pdf_report.py]
    PDF --> Playwright[HTML→PDF<br/>pdf_converter.py]
    
    Composite --> DB[(SQLite/PostgreSQL<br/>Research Instances)]
    DB --> UI
    
    style Orch fill:#4A90E2
    style Scorer fill:#50E3C2
    style Composite fill:#BD10E0
    style FTO fill:#F5A623
```

### Architecture Overview

Sage is implemented as a **FastAPI monolith** with modular agent services. This architecture prioritizes hackathon velocity while maintaining clean separation of concerns.

**Frontend (React + Vite)**
- Card-based agent result layout
- Summary banners per agent (2-line strategic summaries)
- Notification state in left sidebar (Green/Red indicators)
- Monitoring tagging per research instance
- Comparison view for side-by-side analysis
- PDF export buttons

**Backend (FastAPI)**
- `main.py`: API routes, request handling, authentication
- `analysis.py`: Master orchestrator, intent decomposition, agent coordination
- `llm_orchestrator.py`: Agent dispatch, parallel execution, timeout handling
- `agent_scorer.py`: Per-agent scoring logic, hard-block evaluation
- `report_schema.py`: Composite scoring, weighted aggregation, direction determination
- `fto_decision_engine.py`: Freedom-to-Operate risk assessment for Patent Agent
- `generate_pdf_report.py`: PDF compilation, executive summary generation
- `pdf_converter.py`: HTML-to-PDF conversion using Playwright (optional)

**Data Layer**
- SQLite (development) or PostgreSQL (production)
- Research instance persistence
- Monitoring state tracking
- Landscape change history
- Local file storage for generated PDFs

**What We DON'T Have (Hackathon Scope)**:
- No microservices - all agents run in-process
- No message queues (RabbitMQ, SQS)
- No WebSockets - simple HTTP polling
- No Kubernetes, no S3, no Redis
- No enterprise RBAC complexity

## Agent Framework

### Agent Execution Flow

1. User submits research request (drug, indication, geography, risk appetite)
2. `analysis.py` validates input and creates ResearchRequest
3. `llm_orchestrator.py` dispatches queries to all agents in parallel
4. Each agent executes independently (30-second timeout per agent)
5. `agent_scorer.py` evaluates each agent response and assigns score + hard-block flag
6. `report_schema.py` aggregates results and computes composite score
7. `fto_decision_engine.py` performs specialized FTO risk assessment for Patent Agent
8. Results returned to frontend for display
9. `generate_pdf_report.py` compiles PDF on user request

### Agent Contract

All agents implement a standardized interface:

**Input: AgentQuery**
```python
class AgentQuery:
    drug: str              # Drug name (generic or brand)
    indication: str        # Target indication
    geography: str         # Target market (ISO country code)
    risk_appetite: str     # 'Conservative' | 'Moderate' | 'Aggressive'
    context: dict          # Optional additional context
```

**Output: AgentResult**
```python
class AgentResult:
    agent_name: str                # 'Patent' | 'Clinical' | 'IQVIA' | 'Web'
    score: float                   # 0-100
    hard_block: bool               # Critical barrier flag
    confidence: float              # 0-100
    strategic_summary: str         # 2-line conclusion-first summary
    detailed_findings: dict        # Domain-specific structured data
    sources: List[DataSource]      # Data provenance
    execution_time_ms: int
    warnings: List[str]            # Non-blocking issues
```

### MVP Agents (Hackathon Scope)

**1. Patent Agent**
- Searches patent databases (USPTO, EPO, Google Patents)
- Identifies blocking patents for drug-indication combination
- Extracts patent expiry dates and remaining protection periods
- Assesses Freedom-to-Operate (FTO) risk using `fto_decision_engine.py`
- **Hard-block trigger**: Blocking patent with > 3 years remaining protection

**2. Clinical Agent**
- Queries ClinicalTrials.gov API
- Retrieves active and completed trials for indication
- Computes trial volume by phase (I, II, III, IV)
- Identifies competing sponsors and development stage
- **Hard-block trigger**: > 15 active Phase III trials (saturated landscape) OR > 3 recent Phase III failures

**3. IQVIA Agent**
- Retrieves market size and CAGR data (via IQVIA API or mock data)
- Computes competitive concentration (HHI or CR4)
- Assesses market attractiveness based on size, growth, competition
- **Hard-block trigger**: Market size < $50M (Conservative risk appetite) OR HHI > 3000 (monopoly)

**4. Web Intelligence Agent**
- Searches news sources, industry publications, regulatory announcements
- Performs sentiment analysis on recent articles
- Identifies emerging trends and regulatory signals
- **Hard-block trigger**: Recent FDA Complete Response Letter (CRL) OR black box warning within 6 months

### Post-MVP Agents (Future Enhancement)

**5. EXIM Trade Agent** - Import/export dependency, supply chain risk
**6. Internal Knowledge Agent** - Document synthesis, strategic alignment
**7. Monitoring Agent** - Scheduled re-execution, landscape change detection

## Scoring & Hard-Block Logic

### Score Flow Diagram

```mermaid
graph LR
    A[Agent Executes] --> B[Agent Scorer<br/>agent_scorer.py]
    B --> C{Score: 0-100<br/>Hard-Block: bool<br/>Confidence: 0-100}
    
    C --> D[Collect All<br/>Agent Results]
    
    D --> E{Any<br/>Hard-Block<br/>= true?}
    
    E -->|YES| F[Direction = STOP<br/>Skip Composite Scoring]
    E -->|NO| G[Composite Scoring<br/>report_schema.py]
    
    G --> H[Weighted Average<br/>of Agent Scores]
    
    H --> I{Composite<br/>Score}
    
    I -->|0-40| J[Low Priority<br/>STOP]
    I -->|41-70| K[Medium Priority<br/>PROCEED WITH CAUTION]
    I -->|71-100| L[High Priority<br/>PROCEED]
    
    F --> M[Final Direction]
    J --> M
    K --> M
    L --> M
    
    style E fill:#F5A623
    style F fill:#E74C3C
    style G fill:#BD10E0
    style M fill:#4A90E2
```

### Hard-Block Dominance Rule

**Critical Principle**: If ANY agent returns `hard_block = true`, the overall direction is immediately set to **STOP**, regardless of individual agent scores or composite score.

This ensures that critical barriers (blocking patents, regulatory rejections, strategic exclusions) are never overlooked in pursuit of high composite scores.

**Example**:
- IQVIA Agent: score = 95, hard_block = false
- Clinical Agent: score = 85, hard_block = false
- Patent Agent: score = 30, hard_block = **true** (blocking patent with 5 years remaining)
- Web Agent: score = 80, hard_block = false

**Result**: Overall Direction = **STOP** (Patent hard-block dominates)

### Composite Scoring Algorithm

When no hard-blocks exist, `report_schema.py` computes a weighted composite score:

```python
composite_score = (
    iqvia_score * 0.35 +
    clinical_score * 0.30 +
    patent_score * 0.25 +
    web_score * 0.10
)
```

**Weight Adjustment by Risk Appetite**:
- **Conservative**: Increase Patent weight to 0.35, decrease IQVIA to 0.30
- **Moderate**: Use default weights
- **Aggressive**: Increase IQVIA weight to 0.40, decrease Patent to 0.20

### Direction Determination

```python
if any_hard_block:
    direction = "STOP"
elif composite_score >= 71:
    direction = "PROCEED"
elif composite_score >= 41:
    direction = "PROCEED_WITH_CAUTION"
else:
    direction = "STOP"  # Low score also triggers STOP
```

### FTO Decision Engine

The `fto_decision_engine.py` module provides specialized Freedom-to-Operate risk assessment for the Patent Agent:

**Inputs**:
- List of blocking patents with expiry dates
- Patent claim scope (broad vs narrow)
- Active litigation status
- Geography-specific patent coverage

**Outputs**:
- FTO risk level (Clear, Moderate, High, Critical)
- Hard-block recommendation (true if Critical risk)
- Workaround feasibility assessment
- Strategic timing recommendation (wait for expiry vs proceed with risk)

**Logic**:
```python
if blocking_patent_years_remaining > 3 and claim_scope == "broad":
    fto_risk = "Critical"
    hard_block = True
elif active_litigation:
    fto_risk = "Critical"
    hard_block = True
elif blocking_patent_years_remaining <= 1:
    fto_risk = "Moderate"
    hard_block = False
else:
    fto_risk = "High"
    hard_block = False  # Unless Conservative risk appetite
```

## Monitoring & Notifications

### Monitoring Model (Hackathon Scope)

Monitoring is **NOT** a separate live service or cron job. Instead, it's a **background task re-evaluation model**:

**How It Works**:
1. User enables monitoring for a research instance (sets `monitoring_enabled = true`)
2. When user uploads new document OR manually triggers re-run:
   - All agents re-execute with same parameters
   - New scores are computed
   - `report_schema.py` compares new results against baseline (original analysis)
3. If score delta > 15 points OR new hard-block appears:
   - Create `LandscapeChange` record
   - Set `notification_state = 'Red'`
4. Else:
   - Set `notification_state = 'Green'`

**No Scheduled Execution in MVP**: Monitoring is user-triggered, not time-based. This simplifies infrastructure and is sufficient for hackathon demo.

**Post-MVP Enhancement**: Add FastAPI background tasks with APScheduler for daily/weekly re-execution.

### Landscape Change Detection

```python
def detect_landscape_change(baseline: AgentResult, new: AgentResult) -> bool:
    score_delta = abs(new.score - baseline.score)
    new_hard_block = new.hard_block and not baseline.hard_block
    
    return score_delta > 15 or new_hard_block
```

### Notification State Logic

```python
class NotificationState(Enum):
    GREEN = "stable"      # No significant changes detected
    RED = "changed"       # Landscape shift detected, requires attention

# State transitions:
# GREEN → RED: When landscape change detected
# RED → GREEN: When user acknowledges change
```

### UI Notification Display

**Left Sidebar**:
- List of monitored research instances
- Green dot: Stable landscape
- Red dot: Change detected
- Click to view change summary

**Change Summary Card**:
- "Landscape Change Detected on [date]"
- Which agent(s) changed
- Score delta (e.g., "Patent score dropped from 75 to 45")
- New hard-blocks (if any)
- Impact on overall direction
- "Acknowledge" button to reset to Green

## UI Architecture

### Dashboard Layout

```
┌─────────────────────────────────────────────────────────────┐
│  SAGE PHARMACEUTICAL INTELLIGENCE PLATFORM                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │  STRATEGIC SUMMARY BANNER                             │ │
│  │  Composite Score: 72 | Direction: PROCEED             │ │
│  │  Market opportunity with clear FTO path. Monitor      │ │
│  │  competitive trial activity.                          │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ IQVIA Agent  │  │Patent Agent  │  │Clinical Agent│    │
│  │ Score: 85    │  │ Score: 70    │  │ Score: 65    │    │
│  │ ● No Block   │  │ ● No Block   │  │ ● No Block   │    │
│  │              │  │              │  │              │    │
│  │ Market: $800M│  │ FTO: Clear   │  │ 8 active     │    │
│  │ CAGR: 12%    │  │ Expiry: 2025 │  │ Phase III    │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
│  ┌──────────────┐                                          │
│  │ Web Agent    │                                          │
│  │ Score: 75    │                                          │
│  │ ● No Block   │                                          │
│  │              │                                          │
│  │ Positive     │                                          │
│  │ sentiment    │                                          │
│  └──────────────┘                                          │
│                                                             │
│  [Export PDF]  [Enable Monitoring]  [Compare]             │
└─────────────────────────────────────────────────────────────┘
```

### Card Component Structure

Each agent card displays:
- Agent name
- Score (0-100) with color coding (red/yellow/green)
- Hard-block indicator (● Block / ● No Block)
- 2-line strategic summary
- Expandable detailed findings section
- Data sources and confidence level

### Comparison View

Side-by-side layout for 2-4 research instances:
- Aligned agent cards horizontally
- Score differentials highlighted
- Relative ranking displayed
- Export comparative PDF button

## PDF & Reporting

### PDF Generation Flow

1. User clicks "Export PDF"
2. `generate_pdf_report.py` compiles research data
3. Generates HTML template with executive formatting
4. `pdf_converter.py` uses Playwright to render HTML → PDF
5. PDF saved to local storage
6. Download link returned to user

### PDF Structure (Single Research)

**Page 1: Executive Summary**
- Composite score and overall direction
- Strategic recommendation (3-4 sentences)
- Key decision factors
- Critical barriers (if any)

**Pages 2-5: Agent-by-Agent Findings**
- One page per agent
- Agent name and score
- 2-line strategic summary
- Detailed findings (structured data)
- Data sources and confidence level

**Page 6: Methodology**
- Scoring algorithm explanation
- Hard-block logic
- Data source descriptions

### Comparative PDF Structure

**Page 1: Executive Summary**
- Side-by-side composite scores
- Relative ranking with justification
- Key differentiators

**Pages 2-5: Agent Comparison**
- Side-by-side agent cards
- Score differentials
- Visual comparison charts

**Page 6: Recommendation**
- Prioritization rationale
- Risk-adjusted ranking
- Next steps

## Data Models

### Research Instance

```python
class ResearchInstance:
    id: str                        # UUID
    user_id: str
    created_at: datetime
    updated_at: datetime
    
    # Input parameters
    drug: str
    indication: str
    geography: str
    risk_appetite: str             # 'Conservative' | 'Moderate' | 'Aggressive'
    
    # Results
    composite_score: float         # 0-100
    overall_direction: str         # 'STOP' | 'PROCEED_WITH_CAUTION' | 'PROCEED'
    strategic_summary: str
    agent_results: List[AgentResult]
    
    # Monitoring
    monitoring_enabled: bool
    notification_state: str        # 'Green' | 'Red'
    last_monitoring_check: datetime
    landscape_changes: List[LandscapeChange]
    
    # Metadata
    execution_time_ms: int
```

### Landscape Change

```python
class LandscapeChange:
    id: str
    research_id: str
    detected_at: datetime
    severity: str                  # 'Critical' | 'High' | 'Medium' | 'Low'
    change_summary: str
    affected_agents: List[str]
    score_delta: float
    new_hard_blocks: List[str]     # Agent names that triggered new hard-blocks
    acknowledged: bool
    acknowledged_at: datetime
```

## Hackathon Demo Flow

### Demo Scenario: Aspirin for Cardiovascular Disease in US Market

**Step 1: User Input**
- Drug: "Aspirin"
- Indication: "Cardiovascular Disease Prevention"
- Geography: "United States"
- Risk Appetite: "Moderate"

**Step 2: Parallel Agent Execution** (30 seconds total)
- Patent Agent: Searches USPTO, finds patents expired
- Clinical Agent: Queries ClinicalTrials.gov, finds 12 active Phase III trials
- IQVIA Agent: Retrieves market data, $2.5B market, 8% CAGR
- Web Agent: Analyzes news, positive sentiment, no regulatory issues

**Step 3: Scoring & Direction**
- Patent: score = 95, hard_block = false (all patents expired)
- Clinical: score = 60, hard_block = false (moderate competition)
- IQVIA: score = 90, hard_block = false (large market, good growth)
- Web: score = 85, hard_block = false (positive signals)
- **Composite Score: 82**
- **Direction: PROCEED**

**Step 4: Dashboard Display**
- Strategic summary banner: "Strong market opportunity with clear FTO path. Moderate competitive activity in clinical trials. Positive regulatory and market sentiment."
- Agent cards displayed with scores and summaries
- Green indicators (no hard-blocks)

**Step 5: PDF Export**
- User clicks "Export PDF"
- Executive-ready report generated in 5 seconds
- Download link provided

**Step 6: Enable Monitoring**
- User clicks "Enable Monitoring"
- Research instance tagged for tracking
- Green notification indicator in sidebar

**Step 7: Landscape Change Simulation**
- User uploads new patent filing document
- System re-runs Patent Agent
- New blocking patent detected (filed 2024, expires 2044)
- Patent score drops to 20, hard_block = true
- **Direction changes to STOP**
- Notification state → Red
- Change summary displayed: "Critical landscape change: New blocking patent detected with 20 years remaining protection. Overall direction changed from PROCEED to STOP."

## Correctness Properties (Hackathon Scope)

### Core Invariants

**Property 1: Score Range Bounds**
*For any* agent result, the score SHALL be in range [0, 100] and confidence SHALL be in range [0, 100].

**Property 2: Hard-Block Dominance**
*For any* set of agent results where at least one has hard_block = true, the overall direction SHALL be 'STOP' regardless of composite score.

**Property 3: Composite Score Normalization**
*For any* set of agent results with no hard-blocks, the composite score SHALL be in range [0, 100] and weights SHALL sum to 1.0.

**Property 4: Monitoring Delta Detection**
*For any* monitored research instance, when re-execution produces score delta > 15 OR new hard-block, a LandscapeChange SHALL be created.

**Property 5: Schema Validation**
*For any* agent result, it SHALL conform to the AgentResult schema with all required fields present.

**Property 6: Research Instance Persistence Round-Trip**
*For any* research instance, persisting then retrieving SHALL produce equivalent data with no loss.

**Property 7: Direction Consistency**
*For any* composite score, the direction determination SHALL be deterministic and consistent across evaluations.

## Error Handling

### Graceful Degradation

- If 1-2 agents fail: Continue with remaining agents, flag incomplete analysis
- If > 50% agents fail: Abort analysis, return error
- Agent timeout: No retry, move on to preserve latency
- Data source unavailable: Log warning, lower confidence score

### User-Facing Errors

- Input validation: Clear field-level error messages
- Agent failures: "Analysis incomplete - Patent Agent timed out"
- PDF generation: "PDF generation failed - please try again"
- All errors include suggested remediation steps

## Testing Strategy

### Unit Tests (50%)
- Specific scoring examples (IQVIA with market size $500M → expected score)
- Edge cases (empty data, boundary values)
- Error conditions (timeouts, malformed inputs)
- UI component rendering

### Property Tests (30%)
- Score bounds (always 0-100)
- Hard-block dominance (always triggers STOP)
- Schema conformance (all required fields present)
- Round-trip persistence (no data loss)

### Integration Tests (15%)
- API endpoints
- Database operations
- PDF generation
- Agent execution

### E2E Tests (5%)
- Submit research → view results → export PDF → enable monitoring

## Deployment (Hackathon Scope)

### Development
- SQLite database
- Mock external APIs
- Local file storage
- Single FastAPI instance

### Production (Post-Hackathon)
- PostgreSQL database
- Real external APIs (IQVIA, ClinicalTrials.gov)
- Cloud file storage (S3 or Azure Blob)
- Containerized deployment (Docker)
- Simple authentication (API keys or basic auth)

### Future Enhancements (Post-MVP)
- Enterprise SSO (SAML/OIDC)
- Advanced RBAC
- Scheduled monitoring (APScheduler)
- WebSocket real-time updates
- Portfolio-level analytics
- Designed to support enterprise compliance in future versions

## Hackathon Value Proposition

Sage delivers **multi-agent parallel pharmaceutical intelligence** with:

1. **Hard-Block Capital Protection**: Critical barriers never overlooked
2. **Cross-Domain Synthesis**: Patent + Clinical + Market + Web in one view
3. **Contradiction Detection**: Conflicting signals automatically flagged
4. **Landscape Monitoring**: Detect when competitive conditions shift
5. **Executive-Ready Output**: 2-line summaries, PDF reports, comparison engine
6. **Rapid Analysis**: 30-second turnaround vs weeks of manual research

**Demo Impact**: Show EY partners and pharma strategy heads how Sage transforms siloed, subjective portfolio decisions into systematic, data-driven capital allocation with built-in risk protection.
