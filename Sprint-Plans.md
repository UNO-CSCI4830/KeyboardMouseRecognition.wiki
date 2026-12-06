# **Sprint 1:**
**Due: Oct 26, 2026**
The agenda for Sprint 1 is to create a working end-to-end prototype capable of: 

- Recording actions 

- Storing sequences 

- Detecting prefixes 

- Displaying suggestions 

- Replaying actions


| File | Responsibility |
| --- | --- |
| Main | Coordinates the system and connects all major components together. |
| Action | Represents a single keyboard or mouse action performed by the user. |
| Sequence | Represents an ordered collection of actions that make up a workflow. |
| InputTracker | Captures user keyboard and mouse input and converts it into Action objects. |
| SequenceStore | Stores and retrieves recorded sequences for later analysis and replay. Uses in-memory storage (e.g. collections) in Sprint 1. The design should be able to transition to SQLite in Sprint 2. |
| PatternDetector | Detects when current user actions match a stored sequence and selects the best sequence to suggest. For Sprint 1, a sequence is the "best" if it matches the prefix. |
| NotifPopup | Displays automation suggestions and collects approve/dismiss responses. |
| ReplayEngine | Executes the remaining actions of an approved sequence. |

## **Who's Responsible for what in Sprint 1:**
| File | Group Member |
| --- | --- |
| Main | Colin |
| Action | Nick |
| Sequence | Nick |
| InputTracker | Nick |
| SequenceStore | Marvin |
| PatternDetector | Ginnie |
| NotifPopup | Madeline |
| ReplayEngine | Colin |

Nick, as architect, is responsible for Action and Sequence since they are core to the project. Marvin may assist with Sequence because he is learning SQLite in his database class. This is the bottleneck of the project; Action and Sequence need to be defined before we can start significant development on the other classes. 

# **Sprint 2:**
**Sprint 2 is split into two parts:**

Part 1: the first half of the sprint (about 2 weeks). It covers the SQLite migration, the new learning and suggestion components, and the first round of testing.
Part 2: the remaining functional requirements, learning architecture changes, and documentation.

## **Part 1**
| Member | Responsibility |
| --- | --- |
| Colin | Main, Controller, SequenceStore, and schema.sql |
| Nick | Incorporate time delay into Action/Sequence/InputTracker (timestamp info already exists). Make WindowInfo part of Action. |
| Ginnie | SuggestionEngine |
| Tyrone | PatternDetector, ReplayEngine |
| Marvin | SequenceLearner |
| Madeline | Fix the popup issue and create unit tests (**do this first**). Test the current program. Convert raw actions into a conventional, readable action list. |

### New components
- **SequenceLearner:** creates sequences, enforces sequence constraints, and updates sequence counts. It is the only component that populates SequenceStore, and it should not do so until PatternDetector and SuggestionEngine are done.
- **SuggestionEngine:** picks the best match among multiple sequences using length, approval/dismissal history, priority, and other criteria.
- **SequenceStats**: holds statistics such as times approved/dismissed, times used, and replay speed modifier, so Sequence doesn't get bloated.

### Changes to existing code
- Convert storage to **SQLite**.
- Update Main/Controller for the new files and runtime order.
- Clear PatternDetector's buffer when it gets too full.
- Record the **time delay between actions** to handle timing desynchronization.
- Store a default **replay speed modifier** (1.25x or 1.5x) in sequences, adjustable later in settings.

### Database
- schema.sql initializes the tables.
- SequenceStore is the only class that creates and sends SQL queries and returns the results.
- SequenceLearner, PatternDetector, and SuggestionEngine each hold a reference to SequenceStore and use its methods.

### Testing
- Begin unit tests for PatternDetector, Sequence, and Action.

## Part 2

**Goal:** Finish the remaining functional and non-functional requirements, update the learning architecture, and complete the project documentation.

**Remaining FRs to get done:**
(FR2 Recording Controls, FR15 Settings, NFR1 Privacy and Data Security,)
FR8 Pre-execution Validation, FR9 Post-Approval Check, FR12 Hot Keys, 

| Member | Responsibility |
| --- | --- |
| Colin | Schema and SequenceStore changes needed for the learning architecture. |
| Nick | SequenceLearner, plus an InputTracker method to get the input stream of actions. See the learning architecture plan for details. |
| Ginnie | Documentation assistant. |
| Tyrone | stop() functionality with a hotkey. FR8 Pre-execution Validation and FR9 Post-Approval Check. Based on how our requirements are worded, both are effectively post-approval checks. Before replayEngine.replay(...) in Controller, check whether the current window matches the expected window. If it does, continue normally. If not, give the user feedback and stop the replay. |
| Marvin | Documentation. |
| Madeline | FR2 Recording Controls, FR15 Settings, NFR1 Privacy and


