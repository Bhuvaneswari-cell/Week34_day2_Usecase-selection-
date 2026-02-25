## Plan: User Story Reviewer Agent – Full Implementation

**TL;DR:** Build a multi-agent orchestrated system within your existing layered architecture (API/DB/Web). Core flow: API receives stories → Central Orchestrator routes to 7 specialist agents → Each agent scores/analyzes using groqClient with pluggable provider support → Aggregator combines results → Web UI displays findings. Implement in phases: Foundation → Agents → Integration → Explainability.

---

## Implementation Steps

### Phase 1: Foundation & LLM Layer

1. **Create multi-provider LLM abstraction in `server/groqClient.js`**
   - Abstract interface supporting Groq, OpenAI, Anthropic
   - Provider config in environment/config file
   - Implement rate limiting & retry logic

2. **Create `server/orchestrator.js` – Central Orchestrator Agent**
   - Input normalization (handle various story formats)
   - Intent classification & routing logic
   - Specialist agent delegation
   - Results aggregation orchestration

3. **Extend DB layer: MongoDB collections**
   - `story_evaluations` – cache results
   - `agent_decisions` – audit trail per agent
   - `knowledge_mapping` – story↔module relationships
   - `historical_patterns` – defect/risk data from `src/data/`

---

### Phase 2: Specialist Agents

4. **Create `server/agents/` directory with 7 agent modules:**
   - `structureAgent.js` – Actor clarity, AC completeness, NFR clarity, dependencies, traceability (0-20 score, deterministic rubric + LLM calibration)
   - `testabilityAgent.js` – Measurable AC, edge cases, negative paths, test data, automation feasibility (0-20 score)
   - `riskIntelligenceAgent.js` – Defect similarity, severity-weighted trends, module volatility using historical data
   - `complianceAgent.js` – DoR/DoD/QA standards validation
   - `ambiguityAgent.js` – Rule-based lexicon + LLM contextual validation
   - `impactAnalysisAgent.js` – Semantic similarity + defect linkage
   - `aggregationAgent.js` – Combine rubric scores, risk amplification, generate final insight

5. **Load knowledge sources**
   - Parse existing JSON from `src/data/converted-1771515136938.json`
   - Map story↔module relationships in memory or MongoDB
   - Load historical defect data for severity weighting (P1=1.5, P2=1.2, UAT High=1.0)

---

### Phase 3: API Endpoints & Integration

6. **Extend `server/index.js` with REST endpoints:**
   - `POST /api/review-story` – Accept story, trigger orchestrator, return full JSON response
   - `GET /api/review-story/:id` – Retrieve cached evaluation
   - `GET /api/audit-log/:storyId` – Return explainability trace
   - RBAC middleware (tenant isolation, user roles)

7. **Implement execution pipeline (10-phase flow per document):**
   - Normalize → Retrieve Context → Structure → Testability → Risk → Compliance → Impact → Aggregation → Explainability → JSON Output

---

### Phase 4: Frontend Integration

8. **Extend `client/ConvertToJson.js` and create review components:**
   - `ReviewResult.js` – Display scores, gaps, risk level, recommendations
   - `ExplainabilityView.js` – Show scoring rationale, evidence links, retrieved sources
   - Summary dashboard with severity heat map

---

### Phase 5: Explainability & Audit

9. **Implement explainability engine output (per doc Section 10):**
   - `structure_breakdown` – per-criteria scores with justification
   - `retrieved_sources` – which knowledge items informed each decision
   - `risk_evidence_links` – links to historical defects
   - `scoring_rationale` – LLM-generated explanation for calibration adjustments

10. **Add audit logging**
    - Structured logs for every agent decision
    - Timestamp, user, tenant, input/output snapshot
    - Exportable audit trails (JSON/CSV)

---

## Verification Strategy

- **Unit tests**: Each agent scores test stories consistently within ±2 LLM calibration margin
- **Integration tests**: Orchestrator routes correctly, aggregation combines all agent outputs without loss
- **Smoke test**: Submit known story → verify Structure score matches rubric criteria → confirm JSON output matches schema (Section 10)
- **Audit test**: Verify explainability trace contains all retrieved sources and scoring steps
- **Multi-provider test**: Confirm LLM abstraction switches between Groq and fallback provider without breaking agent logic

---

## Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| **Full 7-agent system** | Modular architecture—each agent independently evaluates story, scorable, testable in isolation |
| **JSON-only knowledge (Phase 1)** | Parse `src/data/` JSON files for relationships; build in-memory cache per request (upgrade to Graph DB later if needed) |
| **Multi-provider LLM abstraction** | Allows A/B testing between Groq/OpenAI/Anthropic and failover without rewriting agents |
| **Scoring framework** | Deterministic rubric (weighted criteria) + LLM calibration (±2 max) = reproducible, auditable results |
| **Risk amplification** | Risk score amplifies based on module volatility and defect frequency—prioritizes high-stakes stories |

---

## Output Schema (Section 10 of Architecture Document)

```json
{
  "structure_score": 0,
  "structural_gaps": [],
  "testability_score": 0,
  "missing_acceptance_criteria": [],
  "suggested_enhancements": [],
  "risk_level": "Low | Medium | High",
  "risk_explanation": "",
  "ambiguity_list": [],
  "impacted_modules": [],
  "regression_recommendation": "",
  "historical_risk_patterns": [],
  "recurrence_probability": 0.0,
  "preventive_control_recommendations": [],
  "compliance_gaps": [],
  "audit_impact_indicator": "Low | Medium | High",
  "explainability_trace": {
    "structure_breakdown": {},
    "retrieved_sources": [],
    "risk_evidence_links": [],
    "scoring_rationale": ""
  }
}
```

---

## Next Steps
- [ ] Validate plan against existing codebase structure
- [ ] Create multi-provider LLM abstraction
- [ ] Implement Central Orchestrator
- [ ] Build specialist agents in parallel
- [ ] Integrate with API endpoints
- [ ] Build frontend components
- [ ] Add explainability & audit logging
- [ ] Execute verification strategy
