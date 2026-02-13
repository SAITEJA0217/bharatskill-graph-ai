# Design Document: BharatSkill Graph AI

## Overview

BharatSkill Graph AI is a cloud-native, microservices-based AI platform that addresses India's employability gap through intelligent skill mapping, gap analysis, and personalized recommendations. The system processes job market data and student profiles using NLP, stores skill relationships in a graph database, and generates actionable insights through machine learning models.

The architecture follows a layered approach:
- **Presentation Layer**: Web and mobile interfaces for different user types
- **API Gateway Layer**: Unified entry point with authentication and routing
- **Service Layer**: Microservices for skill extraction, graph operations, forecasting, and recommendations
- **Data Layer**: Graph database for skill relationships, NoSQL for user data, object storage for documents
- **Infrastructure Layer**: AWS cloud services for compute, storage, and ML operations

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Presentation Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
        DASH[Admin Dashboard]
    end
    
    subgraph "API Gateway Layer"
        APIGW[API Gateway]
        AUTH[Authentication Service]
        RATELIMIT[Rate Limiter]
    end
    
    subgraph "Service Layer"
        EXTRACT[Skill Extraction Service]
        GRAPH[Graph Service]
        GAP[Gap Analysis Service]
        ROADMAP[Roadmap Generator]
        FORECAST[Demand Forecaster]
        INDEX[District Index Service]
        MATCH[Job Matching Service]
        NOTIFY[Notification Service]
    end
    
    subgraph "Data Layer"
        GRAPHDB[(Graph Database)]
        NOSQL[(MongoDB)]
        S3[(S3 Storage)]
        CACHE[(Redis Cache)]
    end
    
    subgraph "External Services"
        JOBAPI[Job Board APIs]
        NLP[NLP Models]
        ML[ML Models]
    end
    
    WEB --> APIGW
    MOBILE --> APIGW
    DASH --> APIGW
    
    APIGW --> AUTH
    APIGW --> RATELIMIT
    APIGW --> EXTRACT
    APIGW --> GRAPH
    APIGW --> GAP
    APIGW --> ROADMAP
    APIGW --> FORECAST
    APIGW --> INDEX
    APIGW --> MATCH
    APIGW --> NOTIFY
    
    EXTRACT --> NLP
    EXTRACT --> GRAPHDB
    EXTRACT --> S3
    
    GRAPH --> GRAPHDB
    GRAPH --> CACHE
    
    GAP --> GRAPH
    GAP --> NOSQL
    
    ROADMAP --> GRAPH
    ROADMAP --> ML
    
    FORECAST --> ML
    FORECAST --> NOSQL
    
    INDEX --> GRAPHDB
    INDEX --> NOSQL
    
    MATCH --> GRAPH
    MATCH --> NOSQL
    
    NOTIFY --> NOSQL
    
    JOBAPI --> EXTRACT
```

### Deployment Architecture

The system will be deployed on AWS using a multi-tier architecture:

- **Frontend**: React/Next.js hosted on S3 + CloudFront CDN
- **API Gateway**: AWS API Gateway with Lambda authorizers
- **Services**: Containerized microservices on ECS/EKS with auto-scaling
- **Databases**: 
  - Amazon Neptune (Graph Database) for skill relationships
  - MongoDB Atlas for user data and job postings
  - ElastiCache (Redis) for caching
  - S3 for resume and document storage
- **ML Infrastructure**: SageMaker for model training and hosting
- **Monitoring**: CloudWatch, X-Ray for distributed tracing

## Components and Interfaces

### 1. Skill Extraction Service

**Responsibility**: Extract skills from unstructured text (resumes, job descriptions) using NLP.

**Key Operations**:
- `extractSkillsFromResume(resumeFile, language) → SkillProfile`
- `extractSkillsFromJobDescription(jobText, language) → SkillSet`
- `normalizeSkillName(rawSkill) → standardSkill`

**Technology**:
- NLP Models: spaCy with custom trained NER models for skill extraction
- Skill Taxonomy: Custom ontology based on O*NET, LinkedIn Skills, and Indian job market data
- Language Support: Multilingual models for English and Hindi

**Processing Pipeline**:
1. Document parsing (PDF/DOCX → text)
2. Language detection
3. Named Entity Recognition for skills
4. Skill normalization using fuzzy matching against taxonomy
5. Confidence scoring (0.0 - 1.0)
6. Filter skills with confidence > 0.7

**Interface**:
```
POST /api/v1/extract/resume
Content-Type: multipart/form-data
Body: { file: <resume>, language: "en" | "hi" }
Response: {
  skillProfile: {
    skills: [{ name: string, confidence: float, category: string }],
    experience: string[],
    education: string[]
  }
}

POST /api/v1/extract/job
Content-Type: application/json
Body: { jobDescription: string, language: "en" | "hi" }
Response: {
  skills: [{ name: string, confidence: float, importance: string }],
  role: string,
  industry: string
}
```

### 2. Graph Service

**Responsibility**: Manage the skill graph database, including node/edge operations and graph queries.

**Key Operations**:
- `addSkillNode(skillName, metadata) → nodeId`
- `addRelationship(skill1, skill2, relationshipType, weight) → edgeId`
- `findSkillPath(fromSkill, toSkill) → path[]`
- `getRelatedSkills(skillName, depth) → skills[]`
- `updateEdgeWeight(skill1, skill2, increment) → void`

**Graph Schema**:

Nodes:
- **Skill**: { id, name, category, description, avgSalary }
- **Role**: { id, title, industry, seniorityLevel }
- **Region**: { id, district, state, tier }

Edges:
- **PREREQUISITE**: Skill → Skill (weight: importance)
- **RELATED_TO**: Skill → Skill (weight: co-occurrence)
- **REQUIRES**: Role → Skill (weight: frequency)
- **DEMANDED_IN**: Skill → Region (weight: demand count)

**Graph Algorithms**:
- Shortest path for skill roadmaps
- PageRank for skill importance
- Community detection for skill clustering
- Centrality measures for identifying critical skills

**Interface**:
```
POST /api/v1/graph/skills
Body: { name: string, category: string, metadata: object }
Response: { skillId: string }

GET /api/v1/graph/skills/{skillId}/related?depth=2
Response: { skills: [{ id, name, relationship, weight }] }

GET /api/v1/graph/path?from={skill1}&to={skill2}
Response: { path: [{ skill, relationship }], length: number }
```

### 3. Gap Analysis Service

**Responsibility**: Compare student skill profiles against market demand to identify gaps.

**Key Operations**:
- `analyzeGap(studentId, targetRole, region) → GapAnalysis`
- `calculateMatchPercentage(studentSkills, requiredSkills) → float`
- `rankMissingSkills(missingSkills, marketDemand) → rankedSkills[]`

**Algorithm**:
1. Retrieve student's skill profile
2. Query graph for skills required by target role in specified region
3. Compute intersection (matching skills) and difference (missing skills)
4. Rank missing skills by:
   - Frequency in job postings (demand)
   - Average salary impact
   - Prerequisite relationships
5. Calculate match percentage: (matching skills / required skills) × 100

**Interface**:
```
POST /api/v1/analysis/gap
Body: { studentId: string, targetRole: string, region: string }
Response: {
  matchPercentage: float,
  matchingSkills: [{ name, proficiency, demand }],
  missingSkills: [{ name, importance, avgSalary, demandCount }],
  recommendations: string[]
}
```

### 4. Roadmap Generator Service

**Responsibility**: Generate personalized learning paths based on skill gaps and prerequisites.

**Key Operations**:
- `generateRoadmap(studentId, targetRole, timeframe) → Roadmap`
- `sequenceSkills(skills, prerequisites) → orderedSkills[]`
- `recommendResources(skill) → resources[]`

**Algorithm**:
1. Get gap analysis for student and target role
2. Build dependency graph of missing skills using PREREQUISITE edges
3. Perform topological sort to sequence skills (foundational → advanced)
4. Estimate time for each skill based on complexity and student's learning pace
5. Query external APIs (Coursera, Udemy, NPTEL) for course recommendations
6. Generate milestones (checkpoints every 2-3 skills)

**Roadmap Structure**:
- Phases: Foundation → Intermediate → Advanced
- Each phase contains skills with estimated duration
- Each skill includes recommended courses, projects, and assessment criteria

**Interface**:
```
POST /api/v1/roadmap/generate
Body: { studentId: string, targetRole: string, timeframe: "3m" | "6m" | "12m" }
Response: {
  roadmap: {
    phases: [{
      name: string,
      skills: [{
        name: string,
        duration: string,
        resources: [{ title, url, type, provider }],
        prerequisites: string[]
      }]
    }],
    totalDuration: string,
    milestones: [{ phase, checkpoint, criteria }]
  }
}

PATCH /api/v1/roadmap/{roadmapId}/progress
Body: { skillId: string, completed: boolean }
Response: { updatedRoadmap: Roadmap }
```

### 5. Demand Forecaster Service

**Responsibility**: Predict future skill demand using time-series analysis and ML models.

**Key Operations**:
- `forecastDemand(region, timeHorizon) → Forecast`
- `identifyEmergingSkills(region) → skills[]`
- `identifyDecliningSkills(region) → skills[]`

**ML Approach**:
- **Model**: LSTM (Long Short-Term Memory) neural network for time-series forecasting
- **Features**: 
  - Historical job posting counts per skill
  - Industry growth indicators
  - Economic data (GDP, employment rates)
  - Seasonal patterns
  - Technology adoption trends
- **Training**: Monthly retraining on rolling 24-month window
- **Output**: Demand predictions for 6, 12, and 24 months with confidence intervals

**Data Pipeline**:
1. Aggregate job posting data by skill, region, and month
2. Feature engineering (moving averages, trend indicators, seasonality)
3. Model inference for each skill-region combination
4. Post-processing to identify emerging (>30% growth) and declining (<-20% growth) skills

**Interface**:
```
GET /api/v1/forecast/demand?region={district}&horizon=12m
Response: {
  forecasts: [{
    skill: string,
    currentDemand: number,
    predictedDemand: { "6m": number, "12m": number, "24m": number },
    confidenceInterval: { lower: number, upper: number },
    trend: "emerging" | "stable" | "declining"
  }]
}

GET /api/v1/forecast/emerging?region={district}
Response: { emergingSkills: [{ name, growthRate, currentDemand }] }
```

### 6. District Index Service

**Responsibility**: Calculate and maintain District Skill Index for all Indian districts.

**Key Operations**:
- `calculateDistrictIndex(district) → IndexScore`
- `rankDistricts(state) → rankedDistricts[]`
- `identifyGapDistricts(threshold) → districts[]`

**Index Calculation**:
```
District_Skill_Index = (Supply_Score × 0.4) + (Demand_Alignment_Score × 0.6)

Supply_Score = Σ(student_count_with_skill_i × skill_i_weight) / total_students
Demand_Alignment_Score = Σ(supply_demand_match_i × skill_i_salary_weight) / total_skills

Where:
- skill_i_weight = normalized importance based on salary and demand
- supply_demand_match_i = min(supply, demand) / max(supply, demand)
```

**Update Frequency**: Monthly batch processing

**Interface**:
```
GET /api/v1/index/district/{districtId}
Response: {
  district: string,
  state: string,
  index: float,
  rank: number,
  supplyScore: float,
  demandScore: float,
  topSkills: [{ name, supply, demand }],
  criticalGaps: [{ skill, gap }]
}

GET /api/v1/index/rankings?state={state}
Response: { districts: [{ name, index, rank }] }
```

### 7. Job Matching Service

**Responsibility**: Match students with relevant job opportunities based on skill profiles.

**Key Operations**:
- `matchJobs(studentId, filters) → rankedJobs[]`
- `calculateJobFit(studentSkills, jobRequirements) → fitScore`
- `recommendJobs(studentId, limit) → jobs[]`

**Matching Algorithm**:
1. Retrieve student's skill profile
2. Query active job postings with required skills
3. Calculate fit score for each job:
   ```
   fit_score = (matching_skills / required_skills) × 100
   bonus = +5 for each "nice-to-have" skill matched
   penalty = -10 if missing critical skills
   ```
4. Apply filters (location, salary, experience)
5. Rank jobs by fit score
6. Return top N jobs with gap analysis for each

**Interface**:
```
POST /api/v1/jobs/match
Body: { 
  studentId: string, 
  filters: { location: string[], minSalary: number, maxExperience: number },
  limit: number
}
Response: {
  jobs: [{
    jobId: string,
    title: string,
    company: string,
    location: string,
    fitScore: float,
    matchingSkills: string[],
    missingSkills: string[],
    salary: { min: number, max: number }
  }]
}

GET /api/v1/jobs/recommendations/{studentId}?limit=10
Response: { recommendedJobs: Job[] }
```

### 8. Notification Service

**Responsibility**: Send alerts and notifications to users via email, SMS, and in-app channels.

**Key Operations**:
- `sendNotification(userId, message, channel) → void`
- `scheduleDigest(userId, frequency) → void`
- `getUserPreferences(userId) → preferences`

**Notification Types**:
- Job match alerts (real-time)
- Skill trend updates (weekly)
- Roadmap milestone reminders (based on schedule)
- Weekly digest emails (configurable)

**Channels**:
- Email (AWS SES)
- SMS (AWS SNS)
- In-app notifications (WebSocket)
- Push notifications (Firebase Cloud Messaging)

**Interface**:
```
POST /api/v1/notifications/send
Body: { 
  userId: string, 
  type: "job_match" | "skill_trend" | "milestone",
  message: string,
  channels: ["email", "sms", "in_app"]
}
Response: { sent: boolean, channels: string[] }

PUT /api/v1/notifications/preferences
Body: { 
  userId: string,
  preferences: { 
    email: boolean, 
    sms: boolean, 
    frequency: "realtime" | "daily" | "weekly",
    topics: string[]
  }
}
Response: { updated: boolean }
```

### 9. Authentication Service

**Responsibility**: Handle user authentication, authorization, and session management.

**Key Operations**:
- `register(email, password, userType) → userId`
- `login(email, password) → authToken`
- `verifyToken(token) → userId`
- `resetPassword(email) → void`

**Authentication Methods**:
- Email/password with bcrypt hashing
- OAuth 2.0 (Google, LinkedIn)
- Phone number with OTP verification

**Authorization**:
- Role-Based Access Control (RBAC)
- Roles: Student, Employer, Training_Institute, Government, Admin
- JWT tokens with 24-hour expiration
- Refresh tokens for extended sessions

**Interface**:
```
POST /api/v1/auth/register
Body: { email: string, password: string, userType: string, phone: string }
Response: { userId: string, message: "Verification email sent" }

POST /api/v1/auth/login
Body: { email: string, password: string }
Response: { token: string, refreshToken: string, user: UserProfile }

POST /api/v1/auth/verify
Body: { token: string }
Response: { valid: boolean, userId: string, role: string }
```

## Data Models

### User Data (MongoDB)

```javascript
// Student Profile
{
  _id: ObjectId,
  email: string,
  phone: string,
  passwordHash: string,
  userType: "student" | "employer" | "institute" | "government",
  profile: {
    name: string,
    dateOfBirth: Date,
    gender: string,
    location: {
      district: string,
      state: string,
      tier: number
    },
    education: [{
      degree: string,
      institution: string,
      year: number,
      field: string
    }],
    experience: [{
      company: string,
      role: string,
      duration: string,
      skills: string[]
    }]
  },
  skillProfile: {
    skills: [{
      name: string,
      proficiency: "beginner" | "intermediate" | "advanced",
      lastUsed: Date,
      verified: boolean
    }],
    extractedFrom: "resume" | "manual" | "assessment",
    lastUpdated: Date
  },
  preferences: {
    targetRoles: string[],
    preferredLocations: string[],
    salaryExpectation: { min: number, max: number },
    notifications: {
      email: boolean,
      sms: boolean,
      frequency: string
    }
  },
  employabilityScore: number,
  visibility: "public" | "private",
  createdAt: Date,
  updatedAt: Date
}

// Job Posting
{
  _id: ObjectId,
  jobId: string,
  title: string,
  company: string,
  description: string,
  requiredSkills: [{
    name: string,
    importance: "critical" | "required" | "nice-to-have"
  }],
  location: {
    district: string,
    state: string,
    remote: boolean
  },
  salary: { min: number, max: number, currency: "INR" },
  experience: { min: number, max: number },
  industry: string,
  postedDate: Date,
  expiryDate: Date,
  source: string,
  active: boolean
}

// Roadmap
{
  _id: ObjectId,
  studentId: ObjectId,
  targetRole: string,
  createdAt: Date,
  timeframe: string,
  phases: [{
    name: string,
    order: number,
    skills: [{
      skillId: string,
      name: string,
      duration: string,
      status: "not_started" | "in_progress" | "completed",
      resources: [{
        title: string,
        url: string,
        type: "course" | "tutorial" | "project" | "certification",
        provider: string,
        duration: string
      }],
      completedAt: Date
    }]
  }],
  progress: number,
  lastUpdated: Date
}

// District Index
{
  _id: ObjectId,
  district: string,
  state: string,
  month: Date,
  index: number,
  supplyScore: number,
  demandScore: number,
  metrics: {
    totalStudents: number,
    totalJobs: number,
    topSkills: [{
      name: string,
      supply: number,
      demand: number,
      gap: number
    }]
  },
  rank: {
    stateRank: number,
    nationalRank: number
  }
}
```

### Graph Data (Neptune/Neo4j)

```cypher
// Skill Node
(:Skill {
  id: string,
  name: string,
  category: string,
  description: string,
  avgSalary: number,
  demandCount: number,
  lastUpdated: timestamp
})

// Role Node
(:Role {
  id: string,
  title: string,
  industry: string,
  seniorityLevel: string,
  avgSalary: number
})

// Region Node
(:Region {
  id: string,
  district: string,
  state: string,
  tier: number,
  population: number
})

// Relationships
(:Skill)-[:PREREQUISITE {weight: float, importance: string}]->(:Skill)
(:Skill)-[:RELATED_TO {weight: float, cooccurrence: number}]->(:Skill)
(:Role)-[:REQUIRES {weight: float, frequency: number, importance: string}]->(:Skill)
(:Skill)-[:DEMANDED_IN {weight: float, count: number, month: date}]->(:Region)
(:Role)-[:COMMON_IN {count: number}]->(:Region)
```

### Cache Data (Redis)

```
// Skill taxonomy cache
skill:taxonomy:{skillName} → { id, category, synonyms[], standardName }

// User session cache
session:{userId} → { token, role, lastActivity, preferences }

// Frequently accessed graph queries
graph:related:{skillId}:depth:{n} → [{ skillId, name, relationship, weight }]

// Demand forecast cache
forecast:{region}:{horizon} → { forecasts[], timestamp }

// District index cache
index:district:{districtId} → { index, rank, metrics, timestamp }

// TTL: 1 hour for graph queries, 24 hours for forecasts, 30 days for taxonomy
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, let me analyze the acceptance criteria to determine which are testable as properties, examples, or edge cases.



### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Consolidations:**
1. Language support properties (1.5, 2.3, 15.3) can be combined into one comprehensive multilingual processing property
2. Skill extraction properties (1.1, 2.2, 2.4) can be unified into a comprehensive extraction completeness property
3. CRUD operation properties (10.5, 12.3) follow the same pattern and can use a general state persistence property
4. Bounds checking properties (7.2, 8.1) both verify score ranges and can be combined
5. Ranking/ordering properties (4.2, 7.5, 10.1) all verify correct ordering and can share testing patterns
6. Authentication method properties (12.1, 12.5) are specific examples of the same auth system
7. API format properties (16.5) and error handling (2.5, 11.5) follow similar patterns

**Redundancies Eliminated:**
- Multiple properties about "output completeness" (5.3, 5.4, 6.1, 6.5, 8.3, 8.5, 10.4) can be consolidated into fewer, more comprehensive properties
- Filtering properties (4.4, 9.5, 10.2) follow the same pattern
- State update properties (3.4, 5.5, 8.4) all verify reactive state changes

**Unique Properties Retained:**
- Skill normalization (1.2) - unique round-trip property
- Graph edge weight accumulation (3.3) - unique accumulation property
- Topological ordering for roadmaps (5.2) - unique ordering constraint
- Deduplication (11.2) - unique uniqueness property
- Encryption (13.1) - unique security property
- RBAC (13.5) - unique authorization property

### Correctness Properties

Property 1: Skill Extraction Completeness
*For any* resume or job description containing skills, the Skill_Extraction_Engine should extract all identifiable skills and create a structured output with skill names, confidence scores, and categories.
**Validates: Requirements 1.1, 2.2, 2.4**

Property 2: Skill Normalization Idempotence
*For any* skill name variant (e.g., "JS", "javascript", "JavaScript"), normalizing it should produce a standard form, and normalizing that standard form again should produce the same result (idempotence: normalize(x) = normalize(normalize(x))).
**Validates: Requirements 1.2**

Property 3: Confidence Score Filtering
*For any* skill extraction result, all skills stored in the system should have confidence scores >= 0.7, ensuring low-confidence extractions are filtered out.
**Validates: Requirements 1.4**

Property 4: Error Handling for Invalid Inputs
*For any* corrupted or unparseable document, the system should return a descriptive error message and maintain system stability without crashes.
**Validates: Requirements 2.5**

Property 5: Graph Node Creation
*For any* newly extracted skill that doesn't exist in the Skill_Graph, the system should create a corresponding node with the skill's metadata.
**Validates: Requirements 3.1**

Property 6: Edge Weight Accumulation
*For any* skill-role pair, if the same skill appears in multiple job descriptions for that role, the edge weight between the skill node and role node should increase monotonically.
**Validates: Requirements 3.3**

Property 7: Incremental Graph Updates
*For any* new data ingestion, existing nodes and edges in the Skill_Graph should be preserved (not deleted or reset), with only additions and weight updates occurring.
**Validates: Requirements 3.4**

Property 8: Gap Analysis Completeness
*For any* student profile and target role, the Gap_Analyzer should produce both a set of matching skills (intersection) and missing skills (difference), with the union covering all required skills for the role.
**Validates: Requirements 4.1, 4.3**

Property 9: Skill Ranking by Importance
*For any* list of missing skills, they should be ordered by importance (demand frequency × salary impact), such that for any two consecutive skills in the list, the first has importance >= the second.
**Validates: Requirements 4.2**

Property 10: Regional Demand Filtering
*For any* gap analysis request with a specified region, all demand data used should be filtered to that region, ensuring localized recommendations.
**Validates: Requirements 4.4**

Property 11: Roadmap Topological Ordering
*For any* generated learning roadmap, if skill A is a prerequisite for skill B, then skill A must appear before skill B in the sequence (respecting topological order of the prerequisite graph).
**Validates: Requirements 5.2**

Property 12: Roadmap Resource Completeness
*For any* skill in a generated roadmap, there should be at least one associated learning resource (course, tutorial, or certification).
**Validates: Requirements 5.3**

Property 13: Roadmap State Updates
*For any* skill marked as completed in a roadmap, the roadmap's progress percentage should increase, and subsequent skills that had this as a prerequisite should become available.
**Validates: Requirements 5.5**

Property 14: Forecast Output Structure
*For any* region, demand forecasts should include predictions for 6-month, 12-month, and 24-month horizons, each with confidence intervals.
**Validates: Requirements 6.1, 6.5**

Property 15: Emerging Skill Classification
*For any* skill with predicted demand growth > 30% over the forecast period, it should be classified as "emerging" in the forecast results.
**Validates: Requirements 6.3**

Property 16: Declining Skill Classification
*For any* skill with predicted demand decline > 20% over the forecast period, it should be classified as "declining" in the forecast results.
**Validates: Requirements 6.4**

Property 17: District Index Bounds
*For any* calculated District_Skill_Index, the value should be in the range [0, 100], where 0 indicates maximum skill gap and 100 indicates perfect skill-demand alignment.
**Validates: Requirements 7.2**

Property 18: District Index Weighting
*For any* two skills with different demand levels and salaries, the higher-demand, higher-salary skill should contribute more weight to the District_Skill_Index calculation.
**Validates: Requirements 7.3**

Property 19: District Ranking Order
*For any* set of districts, when ranked by District_Skill_Index, they should be in descending order (highest index first), and districts with the lowest indices should be identified as having the largest skill gaps.
**Validates: Requirements 7.5**

Property 20: Employability Score Bounds
*For any* student with a Skill_Profile, the calculated Employability_Score should be in the range [0, 100].
**Validates: Requirements 8.1**

Property 21: Employability Score Reactivity
*For any* update to a student's Skill_Profile (adding/removing skills, updating proficiency), the Employability_Score should be recalculated immediately, and the new score should reflect the changes.
**Validates: Requirements 8.4**

Property 22: Comparative Score Analysis
*For any* student's Employability_Score, the system should provide comparisons against regional and national averages, showing percentile rankings.
**Validates: Requirements 8.3**

Property 23: Heatmap Data Transformation
*For any* regional demand dataset, the heatmap visualization data should correctly map district IDs to demand values, preserving all districts in the source data.
**Validates: Requirements 9.4**

Property 24: Data Filtering Correctness
*For any* filter applied (by skill, role, or region), the filtered results should only contain items matching the filter criteria, and all matching items should be included.
**Validates: Requirements 9.5**

Property 25: Job Ranking by Match Score
*For any* set of job recommendations for a student, jobs should be ordered by skill match percentage in descending order (highest match first).
**Validates: Requirements 10.1**

Property 26: Job Recommendation Threshold
*For any* job recommended to a student, the student should have at least 60% of the required skills for that job.
**Validates: Requirements 10.2**

Property 27: Geographic Prioritization
*For any* two jobs with equal skill match scores, the job in the student's preferred region should rank higher than the job outside the preferred region.
**Validates: Requirements 10.3**

Property 28: Job Gap Analysis Completeness
*For any* recommended job, the system should provide a list of missing skills (skills required by the job but not in the student's profile).
**Validates: Requirements 10.4**

Property 29: State Persistence for Saved Jobs
*For any* job saved by a student, querying the student's saved jobs should return that job until it is explicitly removed.
**Validates: Requirements 10.5**

Property 30: Job Posting Deduplication
*For any* two job postings with content similarity > 90%, only one should be stored in the active job database, preventing duplicates.
**Validates: Requirements 11.2**

Property 31: Data Archival Preservation
*For any* job posting that expires, it should be moved to the archive (not deleted), and should remain queryable for historical trend analysis.
**Validates: Requirements 11.4**

Property 32: Retry with Exponential Backoff
*For any* failed data source connection, the system should retry with exponentially increasing delays (e.g., 1s, 2s, 4s, 8s), up to a maximum number of attempts.
**Validates: Requirements 11.5**

Property 33: Account Verification Requirement
*For any* new user registration, the account should remain in "unverified" state until email or phone verification is completed, and unverified accounts should not have full system access.
**Validates: Requirements 12.2**

Property 34: Profile Update Persistence
*For any* profile field update by a user, querying the profile immediately after should return the updated value.
**Validates: Requirements 12.3**

Property 35: Profile Visibility Control
*For any* student profile marked as "hidden", employer searches and queries should not return that profile in results.
**Validates: Requirements 12.4**

Property 36: PII Encryption
*For any* personally identifiable information (email, phone, name, address) stored in the database, it should be encrypted at rest, and any transmission should use TLS encryption.
**Validates: Requirements 13.1**

Property 37: Data Deletion Completeness
*For any* user data deletion request, all personal data associated with that user should be removed from all databases within 30 days, with only anonymized aggregate data retained.
**Validates: Requirements 13.3**

Property 38: Consent-Based Data Sharing
*For any* student data access by an employer, there should be an explicit consent record from the student, and without consent, the data should not be accessible.
**Validates: Requirements 13.4**

Property 39: Role-Based Access Control
*For any* user with role R attempting to access resource X, access should be granted if and only if role R has permissions for resource X according to the RBAC policy.
**Validates: Requirements 13.5**

Property 40: Cache Utilization
*For any* frequently accessed data (skill taxonomy, graph queries, forecasts), the first query should hit the database, and subsequent queries within the TTL period should be served from cache.
**Validates: Requirements 14.5**

Property 41: UI Language Consistency
*For any* user with selected language L, all UI elements (labels, buttons, messages) should be displayed in language L after the language selection is applied.
**Validates: Requirements 15.2**

Property 42: Skill Translation Consistency
*For any* skill, its name and description should be translated to the user's selected language, but the underlying skill ID should remain the same across all languages (maintaining taxonomy consistency).
**Validates: Requirements 15.4, 15.5**

Property 43: API Authentication Enforcement
*For any* API request without valid authentication (API key or OAuth token), the system should return HTTP 401 Unauthorized and deny access to the resource.
**Validates: Requirements 16.2**

Property 44: API Rate Limiting
*For any* API key, if the number of requests exceeds 1000 per hour, subsequent requests should return HTTP 429 Too Many Requests until the rate limit window resets.
**Validates: Requirements 16.3**

Property 45: API Response Format
*For any* API response, it should be valid JSON with an appropriate HTTP status code (2xx for success, 4xx for client errors, 5xx for server errors).
**Validates: Requirements 16.5**

Property 46: Job Match Notifications
*For any* new job posting that matches a student's profile with >= 60% skill match, a notification should be triggered and sent via the student's preferred channel (email or SMS).
**Validates: Requirements 17.1**

Property 47: Demand Trend Alerts
*For any* skill in a student's target skill list, if demand increases by > 20% in a forecast period, an alert notification should be sent to the student.
**Validates: Requirements 17.2**

Property 48: Notification Preference Enforcement
*For any* user with notification preferences set (frequency, channels, topics), notifications should only be sent according to those preferences.
**Validates: Requirements 17.3**

Property 49: Daily Notification Limit
*For any* user, the total number of notifications sent in a 24-hour period should not exceed 3, preventing notification overload.
**Validates: Requirements 17.5**

Property 50: Report Data Anonymization
*For any* report generated for training institutes or government agencies, individual student data should be anonymized (aggregated or de-identified), with no personally identifiable information exposed.
**Validates: Requirements 18.5**

## Error Handling

### Error Categories

1. **Input Validation Errors**
   - Invalid file formats (non-PDF/DOCX resumes)
   - Malformed API requests
   - Missing required fields
   - **Handling**: Return 400 Bad Request with descriptive error messages

2. **Authentication/Authorization Errors**
   - Invalid credentials
   - Expired tokens
   - Insufficient permissions
   - **Handling**: Return 401 Unauthorized or 403 Forbidden with error details

3. **Resource Not Found Errors**
   - Non-existent user IDs
   - Invalid skill/job IDs
   - Missing graph nodes
   - **Handling**: Return 404 Not Found with resource identifier

4. **External Service Errors**
   - Job board API failures
   - NLP model unavailability
   - Database connection failures
   - **Handling**: Implement retry logic with exponential backoff, fallback to cached data, return 503 Service Unavailable if critical

5. **Rate Limiting Errors**
   - API rate limit exceeded
   - Too many login attempts
   - **Handling**: Return 429 Too Many Requests with Retry-After header

6. **Data Processing Errors**
   - Skill extraction failures
   - Graph query timeouts
   - Forecast model errors
   - **Handling**: Log errors, return partial results if possible, notify administrators for critical failures

### Error Response Format

All API errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error description",
    "details": {
      "field": "specific field that caused error",
      "reason": "detailed reason"
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "unique-request-id"
  }
}
```

### Logging and Monitoring

- **Error Logging**: All errors logged to CloudWatch with severity levels (ERROR, WARN, INFO)
- **Distributed Tracing**: AWS X-Ray for tracking requests across microservices
- **Alerting**: CloudWatch alarms for:
  - Error rate > 5% of requests
  - API latency > 5 seconds (p95)
  - Database connection failures
  - ML model inference failures
- **Metrics**: Track error rates by service, endpoint, and error type

### Graceful Degradation

- **Skill Extraction**: If NLP model fails, allow manual skill entry
- **Forecasting**: If ML model unavailable, use historical averages
- **Graph Queries**: If graph database slow, serve from cache (may be stale)
- **Notifications**: If email service fails, queue for retry and attempt SMS as backup

## Testing Strategy

### Dual Testing Approach

The BharatSkill Graph AI system requires both unit testing and property-based testing for comprehensive coverage:

- **Unit Tests**: Verify specific examples, edge cases, integration points, and error conditions
- **Property Tests**: Verify universal properties across all inputs through randomized testing

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Unit Testing

**Focus Areas**:
- Specific examples demonstrating correct behavior (e.g., extracting skills from a sample resume)
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions (invalid formats, missing data, service failures)
- Integration points between services (API contracts, database operations)

**Technologies**:
- **Backend**: Jest (Node.js) or pytest (Python) for service testing
- **API**: Supertest for endpoint testing
- **Database**: In-memory databases for isolated testing
- **Mocking**: Mock external services (job board APIs, NLP models)

**Example Unit Tests**:
- Test skill extraction from a sample resume with known skills
- Test gap analysis with a predefined student profile and role
- Test API authentication with valid and invalid tokens
- Test error handling for corrupted file uploads

### Property-Based Testing

**Focus Areas**:
- Universal properties that hold for all inputs (as defined in Correctness Properties section)
- Comprehensive input coverage through randomization
- Invariants that should never be violated
- Round-trip properties (serialize/deserialize, normalize/normalize)

**Technology**: 
- **JavaScript/TypeScript**: fast-check library
- **Python**: Hypothesis library

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each test tagged with: **Feature: bharatskill-graph-ai, Property {N}: {property description}**
- Shrinking enabled to find minimal failing examples

**Example Property Tests**:

```javascript
// Property 2: Skill Normalization Idempotence
// Feature: bharatskill-graph-ai, Property 2: Skill normalization idempotence
test('skill normalization is idempotent', () => {
  fc.assert(
    fc.property(fc.string(), (skillVariant) => {
      const normalized1 = normalizeSkill(skillVariant);
      const normalized2 = normalizeSkill(normalized1);
      return normalized1 === normalized2;
    }),
    { numRuns: 100 }
  );
});

// Property 17: District Index Bounds
// Feature: bharatskill-graph-ai, Property 17: District index bounds
test('district index is always between 0 and 100', () => {
  fc.assert(
    fc.property(
      fc.record({
        supply: fc.array(fc.record({ skill: fc.string(), count: fc.nat() })),
        demand: fc.array(fc.record({ skill: fc.string(), count: fc.nat() }))
      }),
      (districtData) => {
        const index = calculateDistrictIndex(districtData);
        return index >= 0 && index <= 100;
      }
    ),
    { numRuns: 100 }
  );
});

// Property 11: Roadmap Topological Ordering
// Feature: bharatskill-graph-ai, Property 11: Roadmap topological ordering
test('roadmap respects skill prerequisites', () => {
  fc.assert(
    fc.property(
      generateRandomSkillGraph(), // custom generator
      (skillGraph) => {
        const roadmap = generateRoadmap(skillGraph);
        // Verify that for every skill, its prerequisites appear earlier
        return roadmap.every((skill, index) => {
          const prereqs = skillGraph.getPrerequisites(skill);
          return prereqs.every(prereq => 
            roadmap.indexOf(prereq) < index
          );
        });
      }
    ),
    { numRuns: 100 }
  );
});
```

### Integration Testing

**Scope**: Test interactions between multiple services
- Skill extraction → Graph service → Gap analysis flow
- User registration → Profile creation → Employability score calculation
- Job ingestion → Skill extraction → Demand forecasting pipeline

**Environment**: Staging environment with test databases and mock external services

### End-to-End Testing

**Scope**: Test complete user workflows
- Student uploads resume → Views gap analysis → Generates roadmap → Receives job recommendations
- Employer posts job → Skills extracted → Students notified
- Training institute views district index → Generates reports

**Technology**: Playwright or Cypress for web UI testing

### Performance Testing

**Scope**: Verify system meets performance requirements
- Load testing: 1000 concurrent users
- Stress testing: Gradual load increase to find breaking point
- Latency testing: 95th percentile response time < 5 seconds

**Technology**: Apache JMeter or k6

### Security Testing

**Scope**: Verify security controls
- Penetration testing for API endpoints
- Authentication/authorization bypass attempts
- SQL injection and XSS vulnerability scanning
- Data encryption verification

**Technology**: OWASP ZAP, Burp Suite

### Test Coverage Goals

- **Unit Test Coverage**: > 80% code coverage
- **Property Test Coverage**: All 50 correctness properties implemented
- **Integration Test Coverage**: All critical service interactions
- **E2E Test Coverage**: All primary user workflows

### Continuous Integration

- **CI/CD Pipeline**: GitHub Actions or AWS CodePipeline
- **Automated Testing**: All tests run on every commit
- **Quality Gates**: 
  - All tests must pass
  - Code coverage must not decrease
  - No critical security vulnerabilities
- **Deployment**: Automated deployment to staging after tests pass, manual approval for production

