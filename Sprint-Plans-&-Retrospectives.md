# Sprint Plans:
## Sprint 1:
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

## Sprint 2:
**Sprint 2 is split into two parts:**

Part 1: the first half of the sprint (about 2 weeks). It covers the SQLite migration, the new learning and suggestion components, and the first round of testing.
Part 2: the remaining functional requirements, learning architecture changes, and documentation.

### Part 1:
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

### Part 2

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

# Sprint Retrospectives:

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Retrospectives:</h2>
<h3>Sprint 1 Retrospective (Oct 28, 2026)</h3>
<p>Attendance: Colin, Nick, Ginnie, Madeline, Marvin (Tyrone absent). We followed the course slides on sprint retrospectives: what worked, what didn't, and what to start, stop and continue.</p>
<p><strong>What worked</strong></p>
<ul>
<li>Splitting the work by file matched people's roles and availability.</li>
<li>The file plan held. Colin split Main into Main (startup) and Controller, which kept the same design.</li>
<li>Colin's early Main and Controller gave everyone the methods they needed, so the timeline mostly worked.</li>
<li>Everything was finished and demoed.</li>
</ul>
<p><strong>What didn't work</strong></p>
<ul>
<li>Work bunched up on the last day, partly because the sprint start date and scope reached us late.</li>
<li>The daily reviewer was sometimes also coding that day, which made one person a bottleneck.</li>
<li>Not enough testing across files (for example, InputTracker had trouble with held Shift and the question mark).</li>
<li>The demo used manually added sequences instead of a full record, store and compare run.</li>
<li>One member pushed directly to main instead of opening a PR.</li>
<li>Zoom's built-in recording lost the end of our video.</li>
</ul>

Start | Stop | Continue
-- | -- | --
Starting earlier in the sprint | Relying on Zoom's built-in recording | Splitting work by file and role
Two designated code reviewers per day | One reviewer per day | Reviewing and merging through pull requests
Testing more across files | Pushing straight to main | Meeting on Wednesdays
Checking Canvas often |   |  
Recording with OBS Studio as a backup |   |  

</body></html><!--EndFragment-->
</body>
</html>## Retrospectives:

### Sprint 1 Retrospective (Oct 28, 2026)

Attendance: Colin, Nick, Ginnie, Madeline, Marvin (Tyrone absent). We followed the course slides on sprint retrospectives: what worked, what didn't, and what to start, stop and continue.

**What worked**
- Splitting the work by file matched people's roles and availability.
- The file plan held. Colin split Main into Main (startup) and Controller, which kept the same design.
- Colin's early Main and Controller gave everyone the methods they needed, so the timeline mostly worked.
- Everything was finished and demoed.

**What didn't work**
- Work bunched up on the last day, partly because the sprint start date and scope reached us late.
- The daily reviewer was sometimes also coding that day, which made one person a bottleneck.
- Not enough testing across files (for example, InputTracker had trouble with held Shift and the question mark).
- The demo used manually added sequences instead of a full record, store and compare run.
- One member pushed directly to main instead of opening a PR.
- Zoom's built-in recording lost the end of our video.

| Start | Stop | Continue |
|---|---|---|
| Starting earlier in the sprint | Relying on Zoom's built-in recording | Splitting work by file and role |
| Two designated code reviewers per day | One reviewer per day | Reviewing and merging through pull requests |
| Testing more across files | Pushing straight to main | Meeting on Wednesdays |
| Checking Canvas often | | |
| Recording with OBS Studio as a backup | | |

**Changes we made for Sprint 2:** two reviewers per day; a Discord `#pull-requests` channel where every PR is posted and reviewers are tagged; no direct pushes to main; OBS backup recording; storage moved to SQLite.

### Sprint 2 Retrospective (Dec 2026)

Compiled from the Nov 25 check-in, the Dec 2 wrap-up meeting, and team discussion during the final week.

**What worked**
- Keeping SequenceStore as the only file that runs SQL let everyone else use the database without knowing SQL.
- Pull requests with review caught real problems before merging (for example, the missing SQLite driver and schema path in [[#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)).
- Splitting Sprint 2 into two parts with a written plan for each gave everyone a clear task.
- Fast fixes under pressure: batching database saves cut learning time per input from about 140 ms to about 14 ms.

**What didn't work**
- PRs waited a long time for re-review, and some went through several rounds of new requested changes. The team asked for all requested changes in one review.
- Fixes sometimes didn't reach main (a PR targeted a branch that didn't exist; the popup fix wasn't merged into main).
- Schema changes broke old local databases until `automation.db` was deleted.
- The Dec 2 meeting wasn't posted in announcements, and only half the team attended.
- The scope was large for the time available, so replay speed settings were dropped.

| Start | Stop | Continue |
|---|---|---|
| Putting all requested changes in one review | Leaving PRs waiting on re-review | Writing a sprint plan with an owner per file |
| Posting every meeting in announcements with @everyone | Changing the database schema without a migration or reset step | Reviewing every change through pull requests |
| Testing the full build on more than one machine | Merging fixes into side branches instead of main | Posting scrum updates in `#scrum-chat` |
