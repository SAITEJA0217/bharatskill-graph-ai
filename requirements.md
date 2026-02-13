# Requirements Document: BharatSkill Graph AI

## Introduction

BharatSkill Graph AI is an AI-powered Skill Intelligence Infrastructure designed to address India's employability gap by connecting students, educational institutions, employers, and government agencies through intelligent skill mapping, gap analysis, and personalized upskilling recommendations. The system leverages NLP, graph databases, and machine learning to extract skill demand from job market data, analyze individual skill profiles, and generate actionable insights for career development across urban and rural India.

## Glossary

- **Skill_Extraction_Engine**: NLP-based component that parses job descriptions and resumes to identify skills
- **Skill_Graph**: Graph database representing relationships between skills, job roles, industries, and geographic regions
- **Gap_Analyzer**: Component that compares individual skill profiles against market demand
- **Roadmap_Generator**: AI system that creates personalized upskilling paths
- **Demand_Forecaster**: Machine learning model that predicts future skill demand by region
- **District_Skill_Index**: Quantitative measure of skill supply and demand at district level
- **Employability_Score**: Calculated metric indicating job-readiness based on current skills
- **Student**: Individual user seeking skill development and employment opportunities
- **Employer**: Organization posting job requirements and seeking candidates
- **Training_Institute**: College or training center using the system for curriculum planning
- **System**: The BharatSkill Graph AI platform
- **Resume**: Document containing student's educational background, skills, and experience
- **Job_Description**: Document from employers specifying required skills and qualifications
- **Skill_Profile**: Structured representation of an individual's current skills
- **Market_Demand**: Aggregate skill requirements from job postings in a region
- **Upskilling_Roadmap**: Personalized learning path with recommended courses and milestones

## Requirements

### Requirement 1: Skill Extraction from Job Descriptions

**User Story:** As an employer, I want the system to automatically extract skills from job descriptions, so that skill demand data is captured accurately without manual tagging.

#### Acceptance Criteria

1. WHEN a job description is submitted, THE Skill_Extraction_Engine SHALL parse the text and extract all mentioned skills
2. WHEN extracting skills, THE Skill_Extraction_Engine SHALL normalize skill names to standard taxonomy (e.g., "JS" → "JavaScript")
3. WHEN a job description contains ambiguous terms, THE Skill_Extraction_Engine SHALL use context to disambiguate skill references
4. WHEN extraction is complete, THE System SHALL store extracted skills with confidence scores above 0.7
5. THE Skill_Extraction_Engine SHALL process job descriptions in English and Hindi

### Requirement 2: Skill Extraction from Resumes

**User Story:** As a student, I want to upload my resume and have my skills automatically identified, so that I can quickly create my skill profile without manual entry.

#### Acceptance Criteria

1. WHEN a student uploads a resume in PDF or DOCX format, THE Skill_Extraction_Engine SHALL parse the document and extract skills
2. WHEN parsing resumes, THE Skill_Extraction_Engine SHALL identify skills from multiple sections (skills, experience, projects, education)
3. WHEN a resume is in Hindi or English, THE Skill_Extraction_Engine SHALL process it correctly
4. WHEN extraction completes, THE System SHALL create a Skill_Profile with all identified skills and proficiency indicators
5. IF a resume cannot be parsed, THEN THE System SHALL return a descriptive error message and allow manual skill entry

### Requirement 3: Skill Graph Construction

**User Story:** As a system administrator, I want skills to be organized in a graph structure, so that relationships between skills, roles, and industries are captured for intelligent recommendations.

#### Acceptance Criteria

1. WHEN new skills are extracted, THE System SHALL add them as nodes in the Skill_Graph
2. THE Skill_Graph SHALL represent relationships including: skill-to-skill (prerequisite, related), skill-to-role, skill-to-industry, and skill-to-region
3. WHEN a skill appears in multiple job descriptions for the same role, THE System SHALL strengthen the skill-to-role edge weight
4. THE System SHALL update the Skill_Graph incrementally as new data is ingested
5. THE Skill_Graph SHALL support queries for skill paths (e.g., "What skills lead from Python to Machine Learning Engineer?")

### Requirement 4: Student Skill Gap Analysis

**User Story:** As a student, I want to see which skills I'm missing for my target job role, so that I know what to learn next.

#### Acceptance Criteria

1. WHEN a student selects a target job role, THE Gap_Analyzer SHALL compare the student's Skill_Profile against Market_Demand for that role
2. THE Gap_Analyzer SHALL identify missing skills, ranking them by importance (based on frequency in job postings)
3. THE Gap_Analyzer SHALL identify skills the student has that are in demand
4. WHEN generating gap analysis, THE System SHALL consider the student's geographic region for localized demand
5. THE System SHALL present gap analysis results with visual indicators (e.g., percentage match, missing critical skills)

### Requirement 5: Personalized Upskilling Roadmap Generation

**User Story:** As a student, I want a personalized learning roadmap, so that I can systematically acquire the skills needed for my career goals.

#### Acceptance Criteria

1. WHEN a student requests a roadmap, THE Roadmap_Generator SHALL create a learning path based on skill gaps and skill prerequisites
2. THE Roadmap_Generator SHALL sequence skills in logical order (foundational skills before advanced skills)
3. WHEN generating roadmaps, THE System SHALL recommend specific courses, certifications, and resources for each skill
4. THE Roadmap_Generator SHALL estimate time required for each skill acquisition milestone
5. THE System SHALL allow students to mark skills as completed and update the roadmap dynamically

### Requirement 6: Regional Skill Demand Forecasting

**User Story:** As a training institute, I want to see predicted skill demand for my region, so that I can update curriculum to match future market needs.

#### Acceptance Criteria

1. WHEN a region is selected, THE Demand_Forecaster SHALL predict skill demand for the next 6, 12, and 24 months
2. THE Demand_Forecaster SHALL use historical job posting data, industry trends, and economic indicators as input features
3. WHEN forecasting, THE System SHALL identify emerging skills (skills with rapidly increasing demand)
4. WHEN forecasting, THE System SHALL identify declining skills (skills with decreasing demand)
5. THE System SHALL provide confidence intervals for demand predictions

### Requirement 7: District Skill Index Calculation

**User Story:** As a government agency, I want a District Skill Index for all districts in India, so that I can identify regions needing skill development interventions.

#### Acceptance Criteria

1. THE System SHALL calculate a District_Skill_Index for each district based on skill supply (student profiles) and skill demand (job postings)
2. THE District_Skill_Index SHALL range from 0 to 100, where higher scores indicate better skill-demand alignment
3. WHEN calculating the index, THE System SHALL weight critical skills (high-demand, high-salary) more heavily
4. THE System SHALL update the District_Skill_Index monthly as new data is ingested
5. THE System SHALL identify districts with the largest skill gaps (lowest index scores)

### Requirement 8: Employability Score Calculation

**User Story:** As a student, I want to see my employability score, so that I can understand my job-readiness and track improvement over time.

#### Acceptance Criteria

1. WHEN a student has a Skill_Profile, THE System SHALL calculate an Employability_Score from 0 to 100
2. THE Employability_Score SHALL consider: number of in-demand skills, skill proficiency levels, skill recency, and portfolio/project indicators
3. THE System SHALL compare the student's score against regional and national averages
4. WHEN a student updates their Skill_Profile, THE System SHALL recalculate the Employability_Score immediately
5. THE System SHALL provide actionable recommendations to improve the Employability_Score

### Requirement 9: Dashboard Visualization

**User Story:** As a user (student, employer, or institute), I want interactive dashboards, so that I can explore skill trends, gaps, and opportunities visually.

#### Acceptance Criteria

1. THE System SHALL provide role-specific dashboards for students, employers, training institutes, and government users
2. WHEN displaying skill data, THE System SHALL use interactive visualizations (graphs, heatmaps, trend charts)
3. THE System SHALL display the Skill_Graph visually, allowing users to explore skill relationships
4. THE System SHALL display regional demand heatmaps showing skill demand by district
5. THE System SHALL allow users to filter and drill down into specific skills, roles, or regions

### Requirement 10: Job Matching and Recommendations

**User Story:** As a student, I want job recommendations based on my skills, so that I can find opportunities that match my profile.

#### Acceptance Criteria

1. WHEN a student views job recommendations, THE System SHALL rank jobs by skill match percentage
2. THE System SHALL recommend jobs where the student has at least 60% of required skills
3. WHEN recommending jobs, THE System SHALL prioritize opportunities in the student's preferred geographic region
4. THE System SHALL show which skills are missing for each recommended job
5. THE System SHALL allow students to save jobs and track application status

### Requirement 11: Data Ingestion and Processing

**User Story:** As a system administrator, I want continuous ingestion of job market data, so that the system reflects current market conditions.

#### Acceptance Criteria

1. THE System SHALL ingest job postings from multiple sources (job boards, company websites, APIs)
2. WHEN ingesting data, THE System SHALL deduplicate job postings based on content similarity
3. THE System SHALL process and extract skills from new job postings within 24 hours of ingestion
4. THE System SHALL archive historical job postings for trend analysis while maintaining active postings
5. IF a data source is unavailable, THEN THE System SHALL log the error and retry with exponential backoff

### Requirement 12: User Authentication and Profile Management

**User Story:** As a student, I want to create an account and manage my profile, so that my data is saved and accessible across sessions.

#### Acceptance Criteria

1. THE System SHALL support user registration with email, phone number, or social login (Google, LinkedIn)
2. WHEN a user registers, THE System SHALL verify email or phone number before activating the account
3. THE System SHALL allow users to update their profile information (name, location, education, preferences)
4. THE System SHALL allow students to make their profiles visible or hidden to employers
5. THE System SHALL support password reset via email or SMS verification

### Requirement 13: Data Privacy and Security

**User Story:** As a student, I want my personal data to be secure and private, so that my information is not misused.

#### Acceptance Criteria

1. THE System SHALL encrypt all personally identifiable information (PII) at rest and in transit
2. THE System SHALL comply with Indian data protection regulations (Digital Personal Data Protection Act)
3. WHEN a user requests data deletion, THE System SHALL remove all personal data within 30 days
4. THE System SHALL not share student data with employers without explicit consent
5. THE System SHALL implement role-based access control (RBAC) to restrict data access by user type

### Requirement 14: Scalability and Performance

**User Story:** As a system administrator, I want the system to handle millions of users, so that it can serve all of India without performance degradation.

#### Acceptance Criteria

1. THE System SHALL support at least 10 million registered users
2. WHEN processing skill extraction requests, THE System SHALL return results within 5 seconds for 95% of requests
3. THE System SHALL handle at least 1000 concurrent users without performance degradation
4. THE System SHALL use horizontal scaling to handle increased load
5. THE System SHALL implement caching for frequently accessed data (skill graphs, demand forecasts)

### Requirement 15: Multilingual Support

**User Story:** As a rural student, I want to use the system in my preferred language, so that language is not a barrier to accessing opportunities.

#### Acceptance Criteria

1. THE System SHALL support user interfaces in English, Hindi, and at least 5 other Indian regional languages
2. WHEN a user selects a language, THE System SHALL display all UI elements in that language
3. THE Skill_Extraction_Engine SHALL process resumes and job descriptions in English and Hindi
4. THE System SHALL translate skill names and descriptions to the user's selected language
5. WHERE multilingual support is enabled, THE System SHALL maintain consistent skill taxonomy across languages

### Requirement 16: API Access for Integration

**User Story:** As a government agency, I want API access to skill data, so that I can integrate it with existing skill development portals.

#### Acceptance Criteria

1. THE System SHALL provide RESTful APIs for accessing skill demand data, district indices, and forecasts
2. THE System SHALL require API authentication using API keys or OAuth 2.0
3. THE System SHALL implement rate limiting to prevent API abuse (1000 requests per hour per key)
4. THE System SHALL provide API documentation with examples and use cases
5. THE System SHALL return API responses in JSON format with appropriate HTTP status codes

### Requirement 17: Notification and Alerts

**User Story:** As a student, I want to receive notifications about new opportunities and skill trends, so that I stay informed about relevant developments.

#### Acceptance Criteria

1. WHEN new jobs matching a student's profile are posted, THE System SHALL send notifications via email or SMS
2. WHEN a student's target skills show increasing demand, THE System SHALL alert the student
3. THE System SHALL allow users to configure notification preferences (frequency, channels, topics)
4. THE System SHALL send weekly digest emails with personalized insights and recommendations
5. THE System SHALL not send more than 3 notifications per day to avoid overwhelming users

### Requirement 18: Reporting and Analytics

**User Story:** As a training institute, I want reports on student outcomes and skill trends, so that I can measure program effectiveness.

#### Acceptance Criteria

1. THE System SHALL generate reports on student employability score improvements over time
2. THE System SHALL provide reports on skill gap trends for specific cohorts or programs
3. WHEN generating reports, THE System SHALL include visualizations and export options (PDF, CSV)
4. THE System SHALL allow training institutes to compare their students' performance against regional benchmarks
5. THE System SHALL provide anonymized aggregate data to protect student privacy in reports

