# Design Document

## Overview

YojanaMitra is designed as a three-tier architecture consisting of a React-based frontend, Django REST API backend, and Amazon Bedrock AI integration. The system prioritizes accessibility for low-digital-literacy users while providing accurate, multilingual information about government schemes. The architecture emphasizes simplicity, reliability, and cultural sensitivity in both technical implementation and user experience.

The system processes natural language queries in Hindi/Hinglish, matches them against a curated knowledge base of government schemes, and generates contextually appropriate responses using Amazon Bedrock's multilingual capabilities. The design ensures that complex government information is presented in simple, actionable formats that rural and elderly users can easily understand and act upon.

## Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Chat Interface]
        AC[Accessibility Components]
        LH[Language Handler]
    end
    
    subgraph "Backend Layer"
        API[Django REST API]
        QP[Query Processor]
        SM[Scheme Matcher]
        RG[Response Generator]
    end
    
    subgraph "Data Layer"
        KB[Knowledge Base]
        CACHE[Response Cache]
    end
    
    subgraph "AI Layer"
        BEDROCK[Amazon Bedrock]
        NLU[Natural Language Understanding]
        MLG[Multilingual Generation]
    end
    
    UI --> API
    AC --> UI
    LH --> UI
    
    API --> QP
    API --> SM
    API --> RG
    
    QP --> BEDROCK
    SM --> KB
    RG --> BEDROCK
    
    BEDROCK --> NLU
    BEDROCK --> MLG
    
    SM --> CACHE
    RG --> CACHE
```

The architecture follows a clean separation of concerns with the frontend handling user interaction and accessibility, the backend managing business logic and data processing, and the AI layer providing intelligent query understanding and response generation. Caching is implemented at multiple levels to ensure responsive performance even with slower internet connections.

## Components and Interfaces

### Frontend Components

**ChatInterface Component**
- Manages conversation flow and message display
- Implements accessibility features including large fonts, high contrast, and screen reader support
- Handles typing indicators and loading states for better user feedback
- Supports both text input and voice input for users with limited typing ability

**MessageBubble Component**
- Renders individual messages with appropriate styling for user vs system messages
- Breaks long responses into digestible chunks with clear visual separation
- Includes action buttons for common follow-up questions
- Supports rich content display for scheme details and document lists

**AccessibilityWrapper Component**
- Provides consistent accessibility patterns across all UI components
- Manages focus states and keyboard navigation
- Implements ARIA labels and roles for screen reader compatibility
- Handles font size preferences and color contrast adjustments

### Backend Services

**QueryProcessorService**
- Interfaces with Amazon Bedrock for natural language understanding
- Extracts key parameters from user queries (location, age, occupation, income)
- Handles language detection and normalization for Hindi/Hinglish inputs
- Maintains conversation context for multi-turn interactions

**SchemeMatcherService**
- Queries the knowledge base using extracted parameters
- Implements relevance scoring based on user profile and scheme benefits
- Handles geographic filtering for state-specific and central schemes
- Provides fallback matching when exact criteria don't match

**ResponseGeneratorService**
- Formats scheme information into user-friendly responses
- Uses Amazon Bedrock for natural language generation in appropriate language
- Implements response templates for consistent information presentation
- Handles error cases and provides helpful guidance messages

### API Endpoints

```
POST /api/chat/message
- Accepts user messages and returns AI-generated responses
- Request: { "message": string, "conversation_id": string, "user_profile": object }
- Response: { "response": string, "schemes": array, "follow_up_questions": array }

GET /api/schemes/search
- Direct scheme search with filters
- Query params: location, category, income_limit, age_group
- Response: { "schemes": array, "total_count": number }

POST /api/user/profile
- Stores user profile for personalized recommendations
- Request: { "location": string, "age": number, "occupation": string, "income": number }
- Response: { "profile_id": string, "recommended_schemes": array }

GET /api/schemes/{scheme_id}
- Retrieves detailed information for a specific scheme
- Response: { "scheme": object, "application_steps": array, "required_documents": array }
```

## Data Models

### Scheme Model
```python
class Scheme:
    id: str
    name_hindi: str
    name_english: str
    description_hindi: str
    description_english: str
    category: str  # agriculture, education, healthcare, etc.
    eligibility_criteria: dict
    income_limit: int
    age_range: dict  # {"min": 18, "max": 60}
    geographic_scope: str  # central, state, district
    applicable_states: list
    required_documents: list
    application_process: list
    official_website: str
    contact_information: dict
    benefits: dict
    application_deadline: date
    is_active: bool
    created_at: datetime
    updated_at: datetime
```

### Conversation Model
```python
class Conversation:
    id: str
    user_id: str
    messages: list  # [{"role": "user|assistant", "content": str, "timestamp": datetime}]
    user_profile: dict
    extracted_parameters: dict
    recommended_schemes: list
    created_at: datetime
    last_activity: datetime
```

### UserProfile Model
```python
class UserProfile:
    id: str
    location: dict  # {"state": str, "district": str, "pincode": str}
    age: int
    occupation: str
    income_range: str
    family_size: int
    education_level: str
    preferred_language: str
    accessibility_preferences: dict
    created_at: datetime
```

### SchemeEligibility Model
```python
class SchemeEligibility:
    scheme_id: str
    criteria_type: str  # income, age, occupation, location, etc.
    operator: str  # <=, >=, ==, in, not_in
    value: any
    description_hindi: str
    description_english: str
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

After analyzing the acceptance criteria, I've identified properties that can be combined for more comprehensive testing while eliminating redundancy. For example, rather than separate properties for Hindi and Hinglish processing, a single multilingual processing property covers both cases. Similarly, scheme matching properties are consolidated to test the complete matching algorithm rather than individual criteria.

### Query Processing Properties

**Property 1: Multilingual Query Processing**
*For any* user query in Hindi, Hinglish, or mixed language input, the Query_Processor should extract relevant parameters (location, age, occupation, income) regardless of language mixing or colloquial expressions
**Validates: Requirements 1.1, 1.2, 1.3**

**Property 2: Robust Query Parsing**
*For any* user query with spelling mistakes, grammatical errors, or informal language, the Query_Processor should still extract the core intent and parameters
**Validates: Requirements 1.4**

**Property 3: Clarification Request Behavior**
*For any* vague or incomplete query lacking sufficient parameters, the Query_Processor should request specific clarifying information rather than making assumptions
**Validates: Requirements 1.5**

### Scheme Matching Properties

**Property 4: Complete Eligibility Matching**
*For any* user profile with specified criteria (location, age, income, occupation), the Scheme_Matcher should return all schemes where the user meets every eligibility requirement
**Validates: Requirements 2.1, 2.3, 2.4, 2.5**

**Property 5: Relevance-Based Ranking**
*For any* set of matching schemes, the Scheme_Matcher should order results by relevance score and benefit amount, with higher-value schemes appearing first
**Validates: Requirements 2.2**

### Response Generation Properties

**Property 6: Document Name Standardization**
*For any* scheme response containing required documents, the Response_Generator should use common, recognizable names rather than technical or official terminology
**Validates: Requirements 3.3**

**Property 7: Sequential Application Steps**
*For any* scheme with application process, the Response_Generator should provide steps in correct chronological order with clear numbering
**Validates: Requirements 3.4**

**Property 8: Technical Term Explanation**
*For any* response containing technical terms, the Response_Generator should include explanatory text in parentheses or simple language
**Validates: Requirements 3.5**

### Information Completeness Properties

**Property 9: Complete Scheme Information**
*For any* scheme returned in search results, the response should include scheme name, description, key benefits, complete eligibility criteria, required documents, and application steps
**Validates: Requirements 4.1, 4.2, 4.3, 4.4**

**Property 10: Contact Information Inclusion**
*For any* scheme with available contact information or official websites, the response should include these details prominently
**Validates: Requirements 4.5**

### Data Management Properties

**Property 11: Structured Data Consistency**
*For any* scheme record in the Knowledge_Base, all required fields (name, eligibility, documents, process) should be present and properly formatted
**Validates: Requirements 5.1**

**Property 12: Soft Deletion Behavior**
*For any* scheme that becomes discontinued, the Knowledge_Base should mark it as inactive while preserving the record and its history
**Validates: Requirements 5.4**

**Property 13: Change History Tracking**
*For any* modification to scheme information, the Knowledge_Base should maintain a complete audit trail with timestamps and change details
**Validates: Requirements 5.5**

### User Interface Properties

**Property 14: Input Patience**
*For any* user typing session with pauses or slow input, the Chat_Interface should wait without timing out or losing input data
**Validates: Requirements 6.2**

**Property 15: Response Chunking**
*For any* response exceeding a reasonable length threshold, the Chat_Interface should break the information into digestible segments with clear separation
**Validates: Requirements 6.3**

### AI Integration Properties

**Property 16: Bedrock API Integration**
*For any* query processing request, the system should utilize Amazon Bedrock API for natural language understanding and maintain conversation context
**Validates: Requirements 7.1, 7.2**

**Property 17: Uncertainty Handling**
*For any* query with ambiguous intent or insufficient information, the system should ask clarifying questions rather than provide potentially incorrect information
**Validates: Requirements 7.3**

**Property 18: Fallback Suggestions**
*For any* query that returns no matching schemes, the system should suggest alternative schemes or request additional user details
**Validates: Requirements 7.4**

**Property 19: API Error Recovery**
*For any* failed API call to external services, the system should provide graceful error messages and implement appropriate retry mechanisms
**Validates: Requirements 7.5**

### Data Accuracy Properties

**Property 20: Timely Updates**
*For any* scheme information update, the changes should be reflected in user responses within 24 hours of the update
**Validates: Requirements 8.2**

**Property 21: Exception Disclosure**
*For any* scheme with eligibility exceptions or special conditions, the response should prominently mention these caveats
**Validates: Requirements 8.3**

**Property 22: Deadline Prominence**
*For any* scheme with application deadlines, the response should display deadline information prominently and clearly
**Validates: Requirements 8.4**

**Property 23: Uncertainty Disclosure**
*For any* information that may be incomplete or uncertain, the system should advise users to verify with official sources
**Validates: Requirements 8.5**

### User Experience Properties

**Property 24: Loading Feedback**
*For any* operation taking longer than expected, the system should display appropriate loading indicators to keep users informed
**Validates: Requirements 9.4**

**Property 25: Localized Error Messages**
*For any* technical error or system failure, the system should display user-friendly error messages in the user's preferred language
**Validates: Requirements 10.1**

**Property 26: Scope Boundary Handling**
*For any* query outside the system's domain (non-government scheme related), the system should politely redirect users to appropriate resources
**Validates: Requirements 10.2**

**Property 27: Network Error Handling**
*For any* network connectivity issue, the system should provide clear, offline-friendly error messages with guidance
**Validates: Requirements 10.3**

**Property 28: Confusion Detection and Help**
*For any* user interaction pattern indicating confusion, the system should proactively offer examples and guidance on how to ask effective questions
**Validates: Requirements 10.4**

**Property 29: Critical Error Fallback**
*For any* critical system error that prevents normal service, the system should provide alternative contact methods for user assistance
**Validates: Requirements 10.5**

## Error Handling

The system implements comprehensive error handling at multiple levels to ensure graceful degradation and user-friendly experiences:

**API Layer Error Handling**
- Network timeouts: Implement exponential backoff retry with maximum 3 attempts
- Bedrock API failures: Fallback to cached responses or simplified rule-based matching
- Database connection issues: Use read replicas and connection pooling with circuit breaker pattern
- Rate limiting: Queue requests with user feedback about wait times

**Input Validation and Sanitization**
- Query length limits: Maximum 500 characters with clear messaging for longer inputs
- Language detection: Fallback to Hindi if language detection fails
- Malformed requests: Return structured error responses with correction suggestions
- SQL injection prevention: Use parameterized queries and input sanitization

**Business Logic Error Handling**
- No matching schemes: Provide alternative suggestions and profile refinement prompts
- Incomplete user profiles: Guide users through profile completion with clear steps
- Ambiguous queries: Use clarifying questions rather than assumptions
- Data inconsistencies: Log errors and use fallback data sources

**User Experience Error Recovery**
- Session management: Maintain conversation state across temporary disconnections
- Progressive disclosure: Break complex error resolution into manageable steps
- Multilingual error messages: Provide errors in user's preferred language
- Accessibility considerations: Ensure error messages work with screen readers

## Testing Strategy

The testing approach combines comprehensive unit testing for specific scenarios with property-based testing for universal correctness guarantees. This dual approach ensures both concrete functionality and general system reliability.

**Property-Based Testing Implementation**
- Use Hypothesis (Python) for backend property tests and fast-check (JavaScript) for frontend
- Configure minimum 100 iterations per property test to ensure thorough input coverage
- Each property test references its corresponding design document property
- Tag format: **Feature: yojana-mitra, Property {number}: {property_text}**
- Focus on data generation strategies that reflect real user inputs and edge cases

**Unit Testing Coverage**
- API endpoint testing with various input combinations and edge cases
- Database model validation and constraint testing
- Authentication and authorization boundary testing
- Integration testing with mocked external services (Bedrock API)
- Frontend component testing with accessibility validation

**Specialized Testing Areas**
- Multilingual input testing with various Hindi/Hinglish combinations
- Accessibility testing with screen readers and keyboard navigation
- Performance testing under simulated rural internet conditions
- Security testing for input sanitization and data protection
- Cross-browser compatibility testing on basic smartphone browsers

**Test Data Management**
- Curated test dataset of government schemes with known eligibility criteria
- Synthetic user profiles representing target demographics
- Multilingual test queries in Hindi, Hinglish, and common misspellings
- Mock Bedrock API responses for consistent testing environments

The testing strategy emphasizes real-world usage patterns and ensures the system works reliably for users with varying digital literacy levels and diverse linguistic preferences.