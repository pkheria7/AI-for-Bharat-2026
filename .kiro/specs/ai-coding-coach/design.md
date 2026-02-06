# Design Document: AI Coding Coach

## Overview

The AI Coding Coach is a VS Code extension that provides intuition-building learning experiences through real-time observation, misconception identification, and Socratic guidance. The system operates as an embedded coach that watches learners code, identifies when they're operating under incorrect mental models, and intervenes with questions designed to correct their thinking patterns rather than providing solutions.

The architecture follows a layered approach with clear separation between observation (data collection), analysis (misconception detection), intervention (Socratic questioning), and persistence (learning event storage). The system is designed to be non-intrusive, operating asynchronously where possible to avoid blocking the editor, while maintaining responsiveness for critical interventions.

## Architecture

The system consists of five primary layers:

### 1. VS Code Extension Layer
- Integrates with VS Code APIs for editor events, diagnostics, and debugging
- Provides UI components for interventions, challenges, and insights
- Manages extension lifecycle and configuration
- Handles command registration and activation

### 2. Observation Layer
- Monitors code changes through document change events
- Captures compilation and runtime errors from diagnostics
- Tracks debugging behavior (breakpoints, step-through, variable inspection)
- Records timing information for all coding activities
- Buffers events to avoid overwhelming the analysis layer

### 3. Analysis Layer
- Classifies misconceptions based on code patterns and error types
- Maintains a misconception knowledge base with pattern matching rules
- Detects repeated mistakes across sessions
- Determines intervention timing based on learner state
- Assesses learner skill level and progress

### 4. Intervention Layer
- Generates Socratic questions tailored to specific misconceptions
- Manages intervention timing and frequency
- Creates wrong-code challenges based on learner weaknesses
- Handles learner responses and follow-up questioning
- Adapts question difficulty based on learner performance

### 5. Persistence Layer
- Stores learning events locally using SQLite
- Manages session data and aggregation
- Provides optional cloud synchronization
- Generates progress metrics and analytics
- Handles data export and deletion

### Data Flow

```
Code Changes → Observation Layer → Analysis Layer → Intervention Layer → UI
                                         ↓
                                  Persistence Layer
```

## Components and Interfaces

### CodeObserver

**Responsibilities:**
- Subscribe to VS Code document change events
- Capture diagnostic information (errors, warnings)
- Monitor debugging session state
- Emit observation events to the analysis layer

**Interface:**
```typescript
interface CodeObserver {
  startObserving(document: TextDocument): void
  stopObserving(document: TextDocument): void
  onCodeChange(handler: (event: CodeChangeEvent) => void): Disposable
  onError(handler: (event: ErrorEvent) => void): Disposable
  onDebugAction(handler: (event: DebugActionEvent) => void): Disposable
}

interface CodeChangeEvent {
  timestamp: number
  documentUri: string
  changes: TextDocumentContentChangeEvent[]
  fullText: string
}

interface ErrorEvent {
  timestamp: number
  documentUri: string
  diagnostics: Diagnostic[]
  errorType: 'compile' | 'runtime' | 'lint'
}

interface DebugActionEvent {
  timestamp: number
  actionType: 'breakpoint' | 'step' | 'inspect' | 'continue'
  context: DebugContext
}
```

### MisconceptionAnalyzer

**Responsibilities:**
- Classify misconceptions from observation events
- Maintain misconception knowledge base
- Detect repeated patterns
- Calculate intervention priority

**Interface:**
```typescript
interface MisconceptionAnalyzer {
  analyze(event: ObservationEvent): MisconceptionResult
  detectRepeatedMisconception(learnerHistory: LearningEvent[]): RepeatedMisconception[]
  classifyMisconception(code: string, error: ErrorEvent): MisconceptionType
  shouldIntervene(misconception: Misconception, learnerState: LearnerState): InterventionDecision
}

interface MisconceptionResult {
  detected: boolean
  misconceptionType: MisconceptionType
  confidence: number
  codeContext: CodeContext
  priority: 'low' | 'medium' | 'high' | 'critical'
}

interface MisconceptionType {
  category: 'syntax' | 'semantics' | 'algorithm' | 'design' | 'debugging'
  specificType: string
  description: string
  commonPatterns: string[]
}

interface InterventionDecision {
  shouldIntervene: boolean
  reason: string
  suggestedDelay: number
  interventionType: 'question' | 'challenge' | 'observation'
}
```

### SocraticInterventionEngine

**Responsibilities:**
- Generate Socratic questions for misconceptions
- Manage intervention dialogs
- Evaluate learner responses
- Adapt question difficulty

**Interface:**
```typescript
interface SocraticInterventionEngine {
  generateQuestion(misconception: Misconception, context: CodeContext): SocraticQuestion
  evaluateResponse(question: SocraticQuestion, response: string): ResponseEvaluation
  generateFollowUp(evaluation: ResponseEvaluation): SocraticQuestion | null
  adjustDifficulty(learnerPerformance: PerformanceMetrics): void
}

interface SocraticQuestion {
  id: string
  text: string
  misconceptionId: string
  difficulty: number
  expectedReasoningPath: string[]
  hints: string[]
}

interface ResponseEvaluation {
  isCorrect: boolean
  demonstratesUnderstanding: boolean
  identifiedGaps: string[]
  needsFollowUp: boolean
}
```

### ChallengeGenerator

**Responsibilities:**
- Create wrong-code challenges
- Validate challenge solutions
- Tailor difficulty to learner level

**Interface:**
```typescript
interface ChallengeGenerator {
  generateChallenge(misconceptionTypes: MisconceptionType[], difficulty: number): Challenge
  validateSolution(challenge: Challenge, solution: string): ValidationResult
  getHint(challenge: Challenge, attemptCount: number): string | null
}

interface Challenge {
  id: string
  code: string
  language: string
  errorCount: number
  misconceptionTypes: MisconceptionType[]
  difficulty: number
  description: string
}

interface ValidationResult {
  isCorrect: boolean
  errorsFound: number
  errorsRemaining: number
  feedback: string
}
```

### LearningEventStore

**Responsibilities:**
- Persist learning events to local storage
- Aggregate session data
- Provide query interface for analytics
- Handle data synchronization

**Interface:**
```typescript
interface LearningEventStore {
  saveEvent(event: LearningEvent): Promise<void>
  getEventsBySession(sessionId: string): Promise<LearningEvent[]>
  getEventsByTimeRange(start: Date, end: Date): Promise<LearningEvent[]>
  getEventsByMisconceptionType(type: string): Promise<LearningEvent[]>
  deleteAllEvents(): Promise<void>
  exportEvents(format: 'json' | 'csv'): Promise<string>
}

interface LearningEvent {
  id: string
  timestamp: number
  sessionId: string
  eventType: 'code_change' | 'error' | 'intervention' | 'response' | 'challenge'
  misconceptionType?: string
  codeContext: CodeContext
  interventionDetails?: InterventionDetails
  learnerResponse?: string
}
```

### ProgressAnalyzer

**Responsibilities:**
- Calculate progress metrics
- Identify trends in misconceptions
- Generate insights and recommendations
- Detect resolved misconceptions

**Interface:**
```typescript
interface ProgressAnalyzer {
  calculateMetrics(events: LearningEvent[]): ProgressMetrics
  identifyTrends(events: LearningEvent[]): Trend[]
  generateInsights(sessionId: string): SessionInsights
  detectResolvedMisconceptions(learnerHistory: LearningEvent[]): ResolvedMisconception[]
}

interface ProgressMetrics {
  totalSessions: number
  totalMisconceptions: number
  resolvedMisconceptions: number
  repeatedMisconceptions: number
  averageResolutionTime: number
  improvementRate: number
}

interface SessionInsights {
  sessionId: string
  duration: number
  keyMisconceptions: Misconception[]
  interventionCount: number
  learnerEngagement: number
  recommendations: string[]
}
```

### SessionManager

**Responsibilities:**
- Track active coding sessions
- Determine session boundaries
- Aggregate session data
- Manage learner state

**Interface:**
```typescript
interface SessionManager {
  startSession(): Session
  endSession(sessionId: string): Promise<SessionSummary>
  getCurrentSession(): Session | null
  updateLearnerState(state: Partial<LearnerState>): void
  getLearnerState(): LearnerState
}

interface Session {
  id: string
  startTime: number
  endTime?: number
  documentUris: string[]
  eventCount: number
}

interface LearnerState {
  skillLevel: number
  flowState: boolean
  lastInterventionTime: number
  activeDebugging: boolean
  stuckDuration: number
  recentMisconceptions: Misconception[]
}
```

## Data Models

### Core Data Structures

```typescript
// Misconception representation
interface Misconception {
  id: string
  type: MisconceptionType
  detectedAt: number
  codeContext: CodeContext
  confidence: number
  priority: 'low' | 'medium' | 'high' | 'critical'
  resolved: boolean
  interventionCount: number
}

// Code context for analysis
interface CodeContext {
  documentUri: string
  language: string
  lineNumber: number
  columnNumber: number
  surroundingCode: string
  fullCode: string
  errorMessage?: string
  stackTrace?: string
}

// Intervention details
interface InterventionDetails {
  interventionId: string
  misconceptionId: string
  questionText: string
  presentedAt: number
  respondedAt?: number
  learnerResponse?: string
  wasHelpful?: boolean
}

// Trend analysis
interface Trend {
  misconceptionType: string
  frequency: number[]
  timePoints: number[]
  direction: 'improving' | 'stable' | 'worsening'
  significance: number
}

// Resolved misconception tracking
interface ResolvedMisconception {
  misconceptionType: string
  firstOccurrence: number
  lastOccurrence: number
  totalOccurrences: number
  resolutionConfidence: number
}
```

### Storage Schema

The local SQLite database will use the following schema:

```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  start_time INTEGER NOT NULL,
  end_time INTEGER,
  duration INTEGER,
  event_count INTEGER DEFAULT 0
);

CREATE TABLE learning_events (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  timestamp INTEGER NOT NULL,
  event_type TEXT NOT NULL,
  misconception_type TEXT,
  code_context TEXT NOT NULL,
  intervention_details TEXT,
  learner_response TEXT,
  FOREIGN KEY (session_id) REFERENCES sessions(id)
);

CREATE TABLE misconceptions (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL,
  category TEXT NOT NULL,
  first_detected INTEGER NOT NULL,
  last_detected INTEGER NOT NULL,
  occurrence_count INTEGER DEFAULT 1,
  resolved BOOLEAN DEFAULT 0,
  resolution_confidence REAL
);

CREATE INDEX idx_events_session ON learning_events(session_id);
CREATE INDEX idx_events_timestamp ON learning_events(timestamp);
CREATE INDEX idx_events_misconception ON learning_events(misconception_type);
CREATE INDEX idx_misconceptions_type ON misconceptions(type);
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Event Capture During Active Sessions

*For any* active session and any code change, error, or debug action that occurs, the observation layer should capture and emit an event containing the action details.

**Validates: Requirements 1.3**

### Property 2: Error Events Contain Required Context

*For any* error event captured by the system, the event data should include both stack trace information and relevant code context.

**Validates: Requirements 1.4**

### Property 3: Repeated Misconception Detection

*For any* sequence of learning events where the same misconception type appears multiple times, the analysis layer should identify and flag it as a repeated misconception.

**Validates: Requirements 2.2**

### Property 4: Typo vs Conceptual Error Classification

*For any* code error that is a single-character difference from valid code, the classifier should categorize it as a typo rather than a conceptual misconception.

**Validates: Requirements 2.3**

### Property 5: Intervention Format Compliance

*For any* intervention generated by the system, the intervention text should be formatted as a question and should not contain code blocks, syntax examples, or direct solutions.

**Validates: Requirements 3.1, 3.3**

### Property 6: Response Evaluation Completeness

*For any* learner response to a Socratic question, the system should produce an evaluation that includes correctness assessment and identification of understanding gaps.

**Validates: Requirements 3.4**

### Property 7: Adaptive Question Difficulty

*For any* sequence of three or more failed response attempts to questions about the same misconception, the system should adjust the question difficulty level.

**Validates: Requirements 3.5**

### Property 8: Intervention Deferral During Progress

*For any* learner state indicating active progress (successful code changes within the last 2 minutes), non-critical interventions should be deferred.

**Validates: Requirements 4.2**

### Property 9: Stuck Duration Triggers Intervention

*For any* learner state where the same error has persisted for more than 5 minutes without progress, the system should initiate an intervention.

**Validates: Requirements 4.3**

### Property 10: Intervention Rate Limiting

*For any* sequence of interventions not explicitly requested by the learner, the time gap between consecutive interventions should be at least 3 minutes.

**Validates: Requirements 4.4**

### Property 11: Flow State Reduces Interventions

*For any* learner state classified as flow state (rapid successful progress), the intervention frequency should be lower than the baseline intervention frequency.

**Validates: Requirements 4.5**

### Property 12: Challenge Structure Completeness

*For any* generated challenge, the challenge object should contain intentional errors, specify the error count, list the misconception types, and include a description.

**Validates: Requirements 5.1, 5.2**

### Property 13: Challenge Solution Validation

*For any* challenge and proposed solution, the validation function should return whether the solution is correct and how many errors remain.

**Validates: Requirements 5.3, 5.4**

### Property 14: Adaptive Challenge Difficulty

*For any* two learners with different skill levels, challenges generated for the higher skill level should have higher difficulty scores than those for the lower skill level.

**Validates: Requirements 5.5**

### Property 15: Learning Event Persistence Completeness

*For any* learning event persisted to storage, the stored record should include timestamp, code context, session ID, and event type at minimum.

**Validates: Requirements 6.2**

### Property 16: Session Event Aggregation

*For any* completed session, querying events by session ID should return all events that occurred during that session's time range.

**Validates: Requirements 6.4**

### Property 17: Event Retention Duration

*For any* learning event stored in the system, the event should remain accessible for at least 90 days from its creation timestamp.

**Validates: Requirements 6.5**

### Property 18: Progress Metrics Completeness

*For any* set of learning events used to calculate progress, the resulting metrics should include misconception frequency data, resolution rates, and learning velocity measurements.

**Validates: Requirements 7.1, 7.3**

### Property 19: Misconception Resolution Detection

*For any* misconception type that has not appeared in the last 10 consecutive sessions, the system should mark that misconception as resolved.

**Validates: Requirements 7.2**

### Property 20: Persistent Misconception Identification

*For any* misconception type that appears in more than 50% of recent sessions, the system should flag it as persistent and requiring additional focus.

**Validates: Requirements 7.5**

### Property 21: Session Insights Completeness

*For any* generated session insights, the insights should include critical misconceptions addressed, recommendations for practice, and specific examples with timestamps.

**Validates: Requirements 8.2, 8.3, 8.4**

### Property 22: Historical Session Retrieval

*For any* past session that has been completed, the system should be able to retrieve and display the insights for that session.

**Validates: Requirements 8.5**

### Property 23: Data Encryption When Cloud Sync Enabled

*For any* learning event transmitted or stored when cloud synchronization is enabled, the data should be encrypted using industry-standard encryption algorithms.

**Validates: Requirements 10.2**

### Property 24: No External Transmission Without Consent

*For any* code analysis operation performed when the learner has not provided consent for external transmission, the system should not make any network calls to external services.

**Validates: Requirements 10.4**

### Property 25: Error Debugging Strategy Suggestions

*For any* error event that triggers an intervention, the intervention should include suggestions for debugging strategies formatted as Socratic questions.

**Validates: Requirements 11.1**

### Property 26: Debug Action Observation

*For any* active debugging session, the system should capture events for breakpoint hits, variable inspections, and step-through actions.

**Validates: Requirements 11.2**

### Property 27: Random Change Pattern Detection

*For any* sequence of code changes where multiple different approaches are tried within 30 seconds without debugging or error analysis, the system should detect this as a random change pattern and trigger an intervention.

**Validates: Requirements 11.4**

### Property 28: New Learner Skill Assessment

*For any* new learner's first session, the system should perform a skill level assessment and assign an initial skill level score.

**Validates: Requirements 12.1**

### Property 29: Adaptive Intervention Frequency

*For any* concept where the learner demonstrates mastery (3+ consecutive successes), subsequent intervention frequency for that concept should decrease, and for any concept with repeated struggles (3+ consecutive failures), intervention frequency should increase.

**Validates: Requirements 12.2, 12.3, 12.4**

## Error Handling

### Error Categories

The system must handle errors gracefully across several categories:

**1. VS Code API Errors**
- Document access failures
- Diagnostic API unavailability
- Debug adapter disconnection
- Extension activation failures

**Strategy:** Implement retry logic with exponential backoff for transient failures. Log errors and degrade gracefully by disabling affected features while maintaining core observation capabilities.

**2. Analysis Errors**
- Misconception classification failures
- Pattern matching timeouts
- Invalid code context

**Strategy:** Use fallback classification (mark as "unknown" misconception type) and continue operation. Log for later analysis and knowledge base improvement.

**3. Storage Errors**
- Database connection failures
- Disk space exhaustion
- Corruption of event data
- Synchronization failures

**Strategy:** Implement in-memory buffering for temporary storage failures. Provide user notification for critical storage issues. Support data export before attempting recovery operations.

**4. Intervention Generation Errors**
- Question generation failures
- Challenge creation errors
- Response evaluation timeouts

**Strategy:** Use fallback templates for questions. Skip intervention if generation fails critically. Log failures for system improvement.

**5. Network Errors (Cloud Sync)**
- Connection timeouts
- Authentication failures
- Sync conflicts

**Strategy:** Queue events locally and retry with exponential backoff. Provide offline mode with full functionality. Resolve conflicts by preferring local data.

### Error Recovery Patterns

**Graceful Degradation:**
- Core observation continues even if analysis fails
- Local storage continues even if cloud sync fails
- Manual intervention requests work even if automatic detection fails

**User Notification:**
- Critical errors (storage failure, extension crash) show prominent notifications
- Non-critical errors (sync delays, analysis timeouts) show status bar messages
- Provide actionable recovery steps in error messages

**Logging and Diagnostics:**
- All errors logged with context (timestamp, operation, stack trace)
- Diagnostic command to export logs for troubleshooting
- Telemetry (opt-in) for error pattern analysis

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of misconception detection
- Edge cases in intervention timing logic
- Error handling scenarios
- Integration points between components
- VS Code API mocking and interaction patterns

**Property-Based Tests** focus on:
- Universal properties that hold across all inputs
- Invariants in data structures and state transitions
- Round-trip properties (serialization/deserialization)
- Metamorphic properties (relationships between operations)

### Property-Based Testing Configuration

**Library Selection:**
- TypeScript/JavaScript: Use `fast-check` for property-based testing
- Minimum 100 iterations per property test to ensure comprehensive input coverage
- Each property test must reference its design document property using a comment tag

**Tag Format:**
```typescript
// Feature: ai-coding-coach, Property 1: Event Capture During Active Sessions
```

**Example Property Test Structure:**
```typescript
import fc from 'fast-check';

// Feature: ai-coding-coach, Property 2: Error Events Contain Required Context
test('error events always contain stack trace and code context', () => {
  fc.assert(
    fc.property(
      fc.record({
        error: fc.string(),
        code: fc.string(),
        line: fc.nat(),
      }),
      (errorData) => {
        const event = captureErrorEvent(errorData);
        expect(event.stackTrace).toBeDefined();
        expect(event.codeContext).toBeDefined();
        expect(event.codeContext.code).toBeTruthy();
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Coverage Requirements

**Component-Level Testing:**
- CodeObserver: Test event capture, filtering, and emission
- MisconceptionAnalyzer: Test classification accuracy, pattern detection
- SocraticInterventionEngine: Test question generation, response evaluation
- ChallengeGenerator: Test challenge creation, validation
- LearningEventStore: Test CRUD operations, queries, data integrity
- ProgressAnalyzer: Test metric calculations, trend detection
- SessionManager: Test session lifecycle, state management

**Integration Testing:**
- End-to-end flow: Code change → observation → analysis → intervention
- Storage integration: Event persistence and retrieval
- VS Code integration: Extension activation, command registration, UI interaction

**Property Test Distribution:**
- Each correctness property from the design document must have exactly one corresponding property-based test
- Properties should be tested close to their implementation to catch errors early
- Group related properties in the same test file for maintainability

### Testing Anti-Patterns to Avoid

**Don't:**
- Write excessive unit tests for scenarios covered by property tests
- Test implementation details instead of observable behavior
- Mock everything (prefer integration tests for component interactions)
- Skip property tests due to perceived complexity

**Do:**
- Use property tests for universal invariants
- Use unit tests for specific examples and edge cases
- Test error handling paths explicitly
- Validate performance requirements separately from correctness

### Continuous Testing

- Run unit tests on every file save (watch mode)
- Run property tests before commits (pre-commit hook)
- Run full test suite in CI/CD pipeline
- Generate coverage reports and maintain >80% coverage
- Track property test failure rates to identify flaky tests
