# Fraud Agent: Complete Implementation Guide

## What You Have

A fully functional **autonomous fraud investigation system** that:

1. **Researches targets deeply** across web, SEC, FINRA, court records
2. **Extracts facts** with confidence scoring and source validation
3. **Identifies risks** with categorized flags (SEC action, fraud, sanctions, etc.)
4. **Maps connections** as identity graphs (people, companies, relationships)
5. **Streams results** in real-time to frontend
6. **Allows replays** of past investigations

## Features Implemented

### Core Capabilities (✓ All Complete)

#### 1. **Deep Fact Extraction**
- Biographical details (name, location, CRD numbers)
- Professional history (employment, positions, licenses)
- Financial connections (ownership, investments, assets)
- Behavioral patterns (trades, recommendations, misconduct)

**Example**:
```json
{
  "subject": "Timothy Overturf",
  "relation": "owner and CEO of",
  "object": "Sisu Capital, LLC",
  "confidence": 0.95,
  "quote": "Sisu and Timothy Overturf (Sisu's owner and Chief Executive Officer), breached fiduciary duties...",
  "source_url": "https://reports.adviserinfo.sec.gov/..."
}
```

#### 2. **Risk Pattern Recognition**
Automatically flags risks in 14 categories:
- SEC Enforcement Action
- Financial Fraud
- Legal Proceeding
- Sanctions Match
- Undisclosed Relationship
- Shell Company Structure
- Suspended/Revoked License
- Operating After Suspension
- Crypto/Unregistered Securities
- Family Fraud History
- Regulatory Violation
- Misrepresentation
- Asset Concealment
- Fiduciary Breach

**Severity levels**: CRITICAL, HIGH, MEDIUM, LOW

#### 3. **Connection Mapping**
Identity graph showing:
- People (primary target + associates)
- Organizations (companies, funds, agencies)
- Relationships (owner of, founder of, connected to, violated, etc.)
- Confidence scores on each relationship
- Source evidence for each relationship

**Visualization**: Interactive graph in frontend 

#### 4. **Source Validation**
Confidence scoring based on source:
- Official records (SEC, FINRA, courts): 0.95-0.99
- Major news (Reuters, Bloomberg, AP, WSJ): 0.85
- Local news / industry publications: 0.70
- OpenSanctions / OFAC: 0.99
- Unknown / blogs: 0.40

**Filtering**: Only facts with confidence ≥ 0.60 included in risk assessment

#### 5. **Real-time Streaming**
- Investigation progress visible in real-time
- SSE (Server-Sent Events) streaming
- No page refreshes or polling
- Shows final results when stream ends

#### 6. **Multi-iteration Loops**
- Agent 3 (Evaluator) suggests search refinements
- Agent 1 (Researcher) incorporates suggestions next iteration
- Automatic stagnation detection (stops if no new facts/entities)
- Max iterations configurable (default: 8)

#### 7. ** Search**
Multiple queries:
- Tavily (broad web search)
- Serper (targeted site searches: sec.gov, finra.org, etc.)
- OpenSanctions (sanctions list check)
- Up to 6 concurrent searches per iteration

#### 8. **Error Handling**
- 3-retry mechanism for LLM calls (30s gap)
- Graceful fallback for API failures
- Malformed LLM output falls handled

---

## Investigation Flow

### Iteration 1: Broad Sweep
**Researcher**: Generate broad queries
- "Timothy Overturf biography background"
- "Timothy Overturf SEC fraud enforcement"
- "Timothy Overturf family associates"

**Analyst**: Extract all facts
- facts found (from example)

**Evaluator**: Assess risks
- flags found (CRITICAL, HIGH, HIGH)
- Suggest follow-up queries

### Iteration 2-N: Targeted Dives
**Researcher**: Use evaluator's suggestions
- More focused on high-priority entities
- Surgical searches based on gaps

**Analyst**: Extract more facts
- Dedup (don't re-extract same facts)
- Add new entities to queue

**Evaluator**: Update risk assessment
- New flags? New evidence? Refinements?

### When to Stop
- Max iterations reached (default: 8)
- No unsearched entities left
- Stagnation (last 3 iterations found 0 new facts/entities)

---

##  Frontend Features

### User View
- Real-time agent card display
- Thinking indicators (animated dots)
- Query execution logs
- Fact extraction highlights
- Flag discovery markers

### Dev View
- Raw event stream (JSON)
- Event filtering
- Token counting
- Expandable event details

### Tabs
- **User View**: Cleaned-up progress display
- **Dev View**: Raw debugging information

### Final Report
- **Risk Badge**: CRITICAL / HIGH / MEDIUM / LOW
- **Flags**: Categorized risk findings with sources
- **Graph**: Interactive vis-network visualization
- **Facts Table**: All extracted facts with confidence/sources

### History Sidebar
- List of past investigations
- Risk level badge
- Fact/flag counts
- Click to replay


##  Configuration

### .env File
```env
# API Keys (all required for full functionality)
GEMINI_API_KEY=...
TAVILY_API_KEY=...
SERPER_API_KEY=...
GROQ_API_KEY=...
OPENSANCTIONS_API_KEY=...

# MongoDB (optional, currently working)
MONGODB_URI=mongodb+srv://...

# Neo4j (optional)
NEO4J_URI=neo4j+s://...  # <- UPDATE WITH REAL URI
NEO4J_USER=neo4j
NEO4J_PASS=...
```
##  Quick Start

### 1. Start Backend
```bash
cd "c:\Users\Harshith M\Documents\New folder\fraud_agent"
source venv/Scripts/activate
uvicorn server:app --host 0.0.0.0 --port 8000
```

### 2. Start Frontend
```bash
cd frontend
npm run dev
# Visits http://localhost:3000
```

### 3. Run Investigation
- Enter target: "Timothy Overturf"
- Enter context: "CEO of Sisu Capital"
- Click "Run Investigation"
- Watch real-time progress in User View
- See final report with graph
