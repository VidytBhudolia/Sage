# Requirements Document: Sage Pharmaceutical Intelligence Platform

## Introduction

Sage is a multi-agent, web-based strategic intelligence platform designed for pharmaceutical drug repurposing and generic portfolio decisions. The platform orchestrates parallel multi-domain analysis across patent, clinical, market, trade, and internal knowledge signals to produce executive-ready strategic recommendations. The system addresses critical challenges in pharmaceutical decision-making: siloed research, subjective opportunity comparison, delayed competitive signals, and capital allocation under uncertainty.

## Glossary

- **Orchestrator**: The central coordination module (analysis.py) that decomposes user intent, dispatches domain agents in parallel, cross-validates signals, and synthesizes final recommendations
- **Domain_Agent**: A specialized intelligence module responsible for analyzing a specific domain (Patent, Clinical, IQVIA, Web)
- **Hard_Block**: A binary flag indicating a critical barrier that should halt further consideration of an opportunity
- **Composite_Score**: A weighted aggregate score (0-100) derived from multiple domain agent scores
- **Research_Instance**: A single analysis session for a specific drug-indication-geography combination
- **Monitoring_Tag**: A flag enabling user-triggered re-evaluation for a specific research instance
- **Landscape_Change**: A detected shift in competitive, regulatory, or market conditions that affects a monitored research instance
- **Strategic_Summary**: A 2-line conclusion-first statement produced by each domain agent
- **Risk_Appetite**: User-specified tolerance for uncertainty (Conservative, Moderate, Aggressive)
- **FTO_Risk**: Freedom-to-Operate risk indicating potential patent infringement barriers
- **CAGR**: Compound Annual Growth Rate for market projections
- **Notification_State**: Visual indicator (Green/Red) showing whether a monitored research has detected landscape changes

## Requirements

### Requirement 1: User Intent Capture and Decomposition

**User Story:** As a pharmaceutical strategy executive, I want to input my research parameters (drug, indication, geography, risk appetite), so that the system can analyze opportunities aligned with my strategic priorities.

#### Acceptance Criteria

1. WHEN a user provides drug name, indication, geography, and risk appetite, THE System SHALL validate and parse these inputs into structured parameters
2. WHEN required parameters are missing, THE System SHALL return specific error messages indicating which fields are required
3. WHEN a user submits a research request, THE Orchestrator SHALL decompose the intent into domain-specific queries for each active agent (Patent, Clinical, IQVIA, Web)
4. THE System SHALL support structured form input for research parameters
5. WHEN risk appetite is specified, THE System SHALL adjust scoring weights accordingly (Conservative increases Patent weight, Aggressive increases IQVIA weight)

### Requirement 2: IQVIA Market Intelligence Analysis

**User Story:** As a portfolio manager, I want comprehensive market size and competitive analysis, so that I can assess commercial viability and market attractiveness.

#### Acceptance Criteria

1. WHEN the IQVIA_Agent receives a drug-indication-geography query, THE IQVIA_Agent SHALL retrieve current market size data
2. WHEN market data is available, THE IQVIA_Agent SHALL calculate projected CAGR for the specified geography
3. WHEN competitive data exists, THE IQVIA_Agent SHALL compute competitive concentration metrics (HHI or CR4)
4. THE IQVIA_Agent SHALL produce a score (0-100) based on market size, growth rate, and competitive intensity
5. WHEN market size is below threshold OR competitive concentration exceeds threshold, THE IQVIA_Agent SHALL set hard_block to true
6. THE IQVIA_Agent SHALL generate a 2-line strategic summary stating market opportunity and key competitive dynamics
7. THE IQVIA_Agent SHALL return confidence level (0-100) based on data recency and completeness

### Requirement 3: EXIM Trade and Supply Chain Analysis

**User Story:** As a supply chain strategist, I want to understand import/export dependencies and supply chain risks, so that I can evaluate operational feasibility and geopolitical exposure.

#### Acceptance Criteria

1. WHEN the EXIM_Agent receives a drug-geography query, THE EXIM_Agent SHALL retrieve import dependency ratios for the specified geography
2. WHEN export data is available, THE EXIM_Agent SHALL identify primary source countries and concentration risk
3. THE EXIM_Agent SHALL assess supply chain vulnerability based on geopolitical risk indices
4. THE EXIM_Agent SHALL produce a score (0-100) based on supply chain resilience and diversification
5. WHEN import dependency exceeds critical threshold OR primary source is high-risk geography, THE EXIM_Agent SHALL set hard_block to true
6. THE EXIM_Agent SHALL generate a 2-line strategic summary stating supply chain risk and mitigation options
7. THE EXIM_Agent SHALL return confidence level based on data recency and source reliability

### Requirement 4: Patent Landscape and FTO Analysis

**User Story:** As a legal and IP strategist, I want comprehensive patent landscape analysis, so that I can assess freedom-to-operate risk and identify blocking patents.

#### Acceptance Criteria

1. WHEN the Patent_Agent receives a drug-indication query, THE Patent_Agent SHALL identify all relevant patents covering the drug, indication, formulation, and method of use
2. WHEN blocking patents exist, THE Patent_Agent SHALL extract expiry dates and remaining protection periods
3. THE Patent_Agent SHALL assess FTO risk based on patent claim scope and enforceability
4. THE Patent_Agent SHALL produce a score (0-100) based on patent expiry timeline and FTO clearance
5. WHEN blocking patents exist with more than 3 years remaining protection, THE Patent_Agent SHALL set hard_block to true
6. THE Patent_Agent SHALL generate a 2-line strategic summary stating FTO status and key patent barriers
7. THE Patent_Agent SHALL return confidence level based on patent database coverage and claim analysis depth

### Requirement 5: Clinical Trials Competitive Intelligence

**User Story:** As a clinical development strategist, I want to understand ongoing clinical activity and competitive trial landscape, so that I can assess competitive intensity and development risk.

#### Acceptance Criteria

1. WHEN the Clinical_Agent receives a drug-indication query, THE Clinical_Agent SHALL retrieve all active and completed trials for the indication
2. WHEN trial data exists, THE Clinical_Agent SHALL compute trial volume by phase (Phase I, II, III, IV)
3. THE Clinical_Agent SHALL identify competing sponsors and their development stage
4. THE Clinical_Agent SHALL produce a score (0-100) based on trial success rates, competitive activity, and development timeline
5. WHEN competitive trial volume indicates saturated landscape OR recent Phase III failures exceed threshold, THE Clinical_Agent SHALL set hard_block to true
6. THE Clinical_Agent SHALL generate a 2-line strategic summary stating competitive trial landscape and development risk
7. THE Clinical_Agent SHALL return confidence level based on trial database completeness and data recency

### Requirement 6: Internal Knowledge and Strategy Alignment

**User Story:** As a strategy executive, I want the system to synthesize internal documents and assess strategic alignment, so that opportunities are evaluated against our organizational priorities.

#### Acceptance Criteria

1. WHEN the Internal_Agent receives a research query, THE Internal_Agent SHALL search internal document repositories for relevant strategy documents, prior analyses, and decision memos
2. WHEN relevant documents are found, THE Internal_Agent SHALL extract strategic priorities, risk tolerances, and therapeutic area focus
3. THE Internal_Agent SHALL assess alignment between the research opportunity and documented strategic priorities
4. THE Internal_Agent SHALL produce a score (0-100) based on strategic fit and organizational capability match
5. WHEN the opportunity conflicts with documented strategic exclusions OR capability gaps are critical, THE Internal_Agent SHALL set hard_block to true
6. THE Internal_Agent SHALL generate a 2-line strategic summary stating alignment status and key considerations
7. THE Internal_Agent SHALL return confidence level based on document relevance and recency

### Requirement 7: Web Intelligence and Sentiment Analysis

**User Story:** As a competitive intelligence analyst, I want real-time web signals and sentiment analysis, so that I can detect emerging trends and competitive moves.

#### Acceptance Criteria

1. WHEN the Web_Agent receives a drug-indication query, THE Web_Agent SHALL search news sources, industry publications, and regulatory announcements
2. WHEN relevant content is found, THE Web_Agent SHALL perform sentiment analysis on recent articles and announcements
3. THE Web_Agent SHALL identify emerging trends, regulatory signals, and competitive announcements
4. THE Web_Agent SHALL produce a score (0-100) based on positive sentiment, trend momentum, and regulatory favorability
5. WHEN negative regulatory signals OR adverse sentiment trends are detected, THE Web_Agent SHALL set hard_block to true
6. THE Web_Agent SHALL generate a 2-line strategic summary stating key trends and sentiment direction
7. THE Web_Agent SHALL return confidence level based on source credibility and signal consistency

### Requirement 8: Parallel Agent Execution and Orchestration

**User Story:** As a platform user, I want rapid analysis turnaround, so that I can make timely strategic decisions.

#### Acceptance Criteria

1. WHEN a research request is submitted, THE Orchestrator SHALL dispatch all domain agents in parallel using async/await
2. THE Orchestrator SHALL collect responses from all agents with timeout handling (30 seconds per agent)
3. WHEN any agent exceeds timeout threshold, THE Orchestrator SHALL proceed with available results and flag incomplete analysis
4. THE Orchestrator SHALL aggregate agent responses into a unified OrchestrationResult structure
5. THE System SHALL complete full analysis within 60 seconds for standard queries
6. WHEN agent execution fails, THE Orchestrator SHALL log the failure and continue with remaining agents

### Requirement 9: Cross-Validation and Signal Synthesis

**User Story:** As a decision-maker, I want the system to detect contradictions and validate signals across domains, so that I receive reliable and consistent intelligence.

#### Acceptance Criteria

1. WHEN all agent responses are collected, THE Master_Orchestrator SHALL compare signals for consistency
2. WHEN contradictory signals are detected (e.g., positive market outlook but negative clinical landscape), THE Master_Orchestrator SHALL flag the contradiction
3. THE Master_Orchestrator SHALL assess signal reliability by comparing confidence levels across agents
4. WHEN low-confidence signals conflict with high-confidence signals, THE Master_Orchestrator SHALL prioritize high-confidence sources
5. THE System SHALL generate a cross-validation report highlighting signal consistency and detected contradictions
6. WHEN critical contradictions exist, THE Master_Orchestrator SHALL surface them in the executive summary

### Requirement 10: Composite Scoring and Hard-Block Logic

**User Story:** As a portfolio strategist, I want a clear go/no-go recommendation with supporting scores, so that I can prioritize opportunities systematically.

#### Acceptance Criteria

1. WHEN all agent scores are collected, THE Master_Orchestrator SHALL check for any hard_block flags set to true
2. IF any agent returns hard_block equals true, THEN THE Master_Orchestrator SHALL set overall direction to STOP and halt further scoring
3. IF no hard_block flags are true, THEN THE Master_Orchestrator SHALL compute weighted composite score using predefined weights
4. THE Master_Orchestrator SHALL adjust weights based on user-specified risk appetite
5. THE Composite_Score SHALL be normalized to 0-100 scale with clear interpretation thresholds (0-40: Low Priority, 41-70: Medium Priority, 71-100: High Priority)
6. THE Master_Orchestrator SHALL generate an overall strategic recommendation (STOP, PROCEED WITH CAUTION, PROCEED)
7. THE System SHALL display which agent(s) triggered hard_block when direction is STOP

### Requirement 11: Executive Dashboard and Card-Based Layout

**User Story:** As an executive user, I want a clean, modular dashboard with conclusion-first presentation, so that I can quickly grasp strategic implications.

#### Acceptance Criteria

1. WHEN a research analysis completes, THE System SHALL display results in a card-based modular layout
2. WHEN displaying agent results, THE System SHALL show each domain agent as a separate card with score, hard-block status, and 2-line summary
3. THE System SHALL position the overall strategic summary banner at the top of the dashboard
4. THE Strategic_Summary banner SHALL display composite score, overall direction, and key decision factors
5. WHEN a user clicks on an agent card, THE System SHALL expand to show detailed findings and data sources
6. THE Dashboard SHALL use visual hierarchy to emphasize conclusion over supporting data
7. THE System SHALL use color coding for scores (red: 0-40, yellow: 41-70, green: 71-100)

### Requirement 12: Side-by-Side Research Comparison

**User Story:** As a portfolio manager, I want to compare multiple research opportunities side-by-side, so that I can prioritize capital allocation across competing options.

#### Acceptance Criteria

1. WHEN a user selects multiple research instances, THE System SHALL display them in side-by-side comparison view
2. THE Comparison_View SHALL align agent cards horizontally for direct comparison
3. THE System SHALL highlight score differentials and key distinguishing factors between opportunities
4. WHEN comparing research instances, THE System SHALL compute relative ranking based on composite scores
5. THE System SHALL generate a comparative summary identifying the highest-priority opportunity with justification
6. THE Comparison_View SHALL support export to PDF with side-by-side layout preserved
7. THE System SHALL support comparison of up to 4 research instances simultaneously

### Requirement 13: Monitoring and Landscape Change Detection

**User Story:** As a strategy analyst, I want to track research opportunities over time, so that I am alerted when competitive or regulatory landscapes shift.

#### Acceptance Criteria

1. WHEN a user enables monitoring for a research instance, THE System SHALL tag the research with a monitoring flag (monitoringEnabled = true)
2. WHEN monitoring is enabled AND user triggers re-evaluation (manual or document upload), THE System SHALL re-execute domain agents with same parameters
3. WHEN re-execution completes, THE System SHALL compare new results against baseline results
4. WHEN score changes exceed threshold (>15 points) OR new hard-block flags appear, THE System SHALL flag a landscape change
5. WHEN a landscape change is detected, THE System SHALL update the research instance notification state to Red
6. THE System SHALL generate a change summary highlighting what shifted and the impact on recommendation
7. WHEN no significant changes are detected, THE System SHALL maintain notification state as Green

### Requirement 14: Notification State and Alert Management

**User Story:** As a platform user, I want clear visual indicators of research status, so that I can quickly identify which opportunities require attention.

#### Acceptance Criteria

1. WHEN a research instance is stable (no landscape changes), THE System SHALL display a green notification indicator
2. WHEN a landscape change is detected, THE System SHALL display a red notification indicator
3. WHEN a user views a research instance with red notification, THE System SHALL display the change summary prominently
4. THE System SHALL maintain notification history showing all detected changes with timestamps
5. WHEN a user acknowledges a landscape change, THE System SHALL reset notification state to green
6. THE Dashboard SHALL display notification counts for monitored research instances
7. THE System SHALL support filtering research instances by notification state

### Requirement 15: PDF Export for Single and Comparative Reports

**User Story:** As an executive, I want to export research findings to PDF, so that I can share insights with stakeholders and include in decision memos.

#### Acceptance Criteria

1. WHEN a user requests PDF export for a single research instance, THE Report_Generator_Agent SHALL compile all agent findings into a structured PDF document
2. THE PDF SHALL include executive summary, composite score, agent-by-agent findings, and data sources
3. WHEN a user requests comparative PDF export, THE Report_Generator_Agent SHALL generate side-by-side comparison layout
4. THE PDF SHALL maintain visual hierarchy with conclusion-first presentation
5. THE PDF SHALL include metadata (generation date, user, parameters, confidence levels)
6. THE System SHALL generate PDF within 10 seconds for single reports and 20 seconds for comparative reports
7. THE PDF SHALL be formatted for executive readership with minimal technical jargon

### Requirement 16: State Management and Session Persistence

**User Story:** As a platform user, I want my research sessions to persist, so that I can return to prior analyses and track decision history.

#### Acceptance Criteria

1. WHEN a research analysis completes, THE System SHALL persist the research instance with all agent results to the database
2. THE System SHALL assign a unique identifier (UUID) to each research instance
3. WHEN a user returns to the platform, THE System SHALL display all prior research instances with status indicators
4. THE System SHALL support filtering research instances by drug, indication, geography, or date
5. WHEN a user selects a prior research instance, THE System SHALL restore the full analysis view
6. WHEN monitoring is enabled, THE System SHALL update the persisted research instance with new results after re-evaluation

### Requirement 17: Security and Data Protection (MVP Scope)

**User Story:** As a compliance officer, I want basic security controls, so that sensitive pharmaceutical intelligence is protected.

#### Acceptance Criteria

1. WHEN a user accesses the platform, THE System SHALL authenticate the user using API keys or session tokens
2. THE System SHALL enforce basic access control (users can only view their own research instances)
3. WHEN a user performs any action, THE System SHALL log the action with timestamp and user ID
4. THE System SHALL encrypt data in transit using HTTPS/TLS
5. THE System SHALL store passwords using secure hashing (bcrypt or similar)

### Requirement 18: Error Handling and Graceful Degradation

**User Story:** As a platform user, I want the system to handle errors gracefully, so that partial agent failures don't block my analysis.

#### Acceptance Criteria

1. WHEN 1-2 agents fail or timeout, THE System SHALL continue with remaining agents and flag incomplete analysis
2. WHEN more than 50% of agents fail, THE System SHALL abort analysis and return a clear error message
3. WHEN input validation fails, THE System SHALL return specific field-level error messages
4. WHEN PDF generation fails, THE System SHALL return an error with retry option
5. WHEN database connection fails, THE System SHALL return 500 error and log for investigation
6. THE System SHALL include human-readable error messages with suggested remediation steps

### Requirement 21: MVP vs Post-MVP Feature Roadmap

**User Story:** As a product manager, I want a clear delineation between MVP and future features, so that we can deliver value quickly while planning for scale.

#### MVP Scope (Hackathon Demo-Ready)

1. THE MVP SHALL include Patent_Agent, Clinical_Agent, IQVIA_Agent, and Web_Agent (4 core agents)
2. THE MVP SHALL support single research analysis with composite scoring and hard-block logic
3. THE MVP SHALL provide executive dashboard with card-based layout and strategic summary banner
4. THE MVP SHALL support PDF export for single research instances
5. THE MVP SHALL support PDF export for comparative analysis (2-4 research instances side-by-side)
6. THE MVP SHALL implement monitoring tagging (user-triggered re-evaluation, not scheduled)
7. THE MVP SHALL implement notification state (Green/Red indicators) for landscape changes
8. THE MVP SHALL use SQLite or PostgreSQL for persistence
9. THE MVP SHALL use local file storage for PDFs
10. THE MVP SHALL implement basic authentication (API keys or simple session management)
11. THE MVP SHALL use structured form input (not natural language parsing)

#### Post-MVP Scope (Future Enhancements)

1. THE Post-MVP System SHALL add EXIM_Agent and Internal_Agent
2. THE Post-MVP System SHALL implement scheduled monitoring with APScheduler (daily/weekly re-execution)
3. THE Post-MVP System SHALL add natural language input parsing
4. THE Post-MVP System SHALL implement chat-based interaction for follow-up questions
5. THE Post-MVP System SHALL add API for external integration and bulk analysis
6. THE Post-MVP System SHALL implement enterprise SSO (SAML/OIDC)
7. THE Post-MVP System SHALL implement advanced RBAC with roles (Viewer, Analyst, Manager, Admin)
8. THE Post-MVP System SHALL add comprehensive audit logging for compliance
9. THE Post-MVP System SHALL add portfolio-level analytics and capital allocation optimization
10. THE Post-MVP System SHALL add WebSocket support for real-time progress updates

## Notes

- All agents must return results within timeout thresholds to ensure rapid analysis
- The system prioritizes executive clarity over technical depth in presentation
- Hard-block logic ensures critical barriers are never overlooked in scoring
- Monitoring enables proactive response to landscape shifts
- The platform is designed for hackathon demonstration with clear path to production scale
