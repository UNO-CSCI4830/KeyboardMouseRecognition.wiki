<html>
<body>
<!--StartFragment--><html><head></head><body><p>Our team ran scrum two ways:</p>
<ul>
<li><strong>Scrum posts (async):</strong> before working, each member posted in our Discord <code>#scrum-chat</code> channel answering three questions: <em>What did you do yesterday? What will you do today? Is anything in your way?</em> The professor confirmed by email that scrum posts don't need to be daily, just a few per sprint.</li>
<li><strong>Team meetings (live):</strong> planning meetings, a retrospective, and check-ins on Discord/Zoom. The scribe recorded them and shared notes afterward.</li>
</ul>
<p>Sprint planning meetings and retrospectives are summarized on the <a href="https://claude.ai/chat/Sprint-Plans-&amp;-Retrospectives">Sprint Plans &amp; Retrospectives</a> page.</p>
<h2>Team meetings</h2>

Date | Meeting | Attendance | Key outcomes
-- | -- | -- | --
Oct 21 | Sprint 1 Planning | 5 of 6 (Tyrone absent) | File owners set; build order (Action and Sequence first); PR-based code review with a daily reviewer; scrum posts, bug repository and product backlog set up.
Oct 28 | Sprint 1 Retrospective | 5 of 6 (Tyrone absent) | Start earlier in the sprint, two reviewers per day, no direct pushes to main, OBS backup recording.
Nov 4 | Sprint 2 Planning | 6 of 6 | SequenceLearner, SuggestionEngine and SequenceStats added; move storage to SQLite; record delays between actions.
Nov 25 | Sprint 2 Check-In | 6 of 6 | Full working build due Nov 29; unit tests due Nov 30; then bug fixes, validation, window checking and settings.
Dec 2 | Project Wrap-Up Planning | 3 of 6 (Nick, Ginnie, Tyrone absent) | Remaining FRs (FR2, FR8, FR9, FR12, FR15, NFR1) assigned; learning architecture rework; replay speed dropped; documentation split.

</body></html><!--EndFragment-->
</body>
</html>Our team ran scrum two ways:

- **Scrum posts (async):** before working, each member posted in our Discord `#scrum-chat` channel answering three questions: *What did you do yesterday? What will you do today? Is anything in your way?* The professor confirmed by email that scrum posts don't need to be daily, just a few per sprint.
- **Team meetings (live):** planning meetings, a retrospective, and check-ins on Discord/Zoom. The scribe recorded them and shared notes afterward.

Sprint planning meetings and retrospectives are summarized on the [[Sprint Plans & Retrospectives](https://claude.ai/chat/Sprint-Plans-&-Retrospectives)](Sprint-Plans-&-Retrospectives) page.

## Team meetings

| Date | Meeting | Attendance | Key outcomes |
|---|---|---|---|
| Oct 21 | Sprint 1 Planning | 5 of 6 (Tyrone absent) | File owners set; build order (Action and Sequence first); PR-based code review with a daily reviewer; scrum posts, bug repository and product backlog set up. |
| Oct 28 | Sprint 1 Retrospective | 5 of 6 (Tyrone absent) | Start earlier in the sprint, two reviewers per day, no direct pushes to main, OBS backup recording. |
| Nov 4 | Sprint 2 Planning | 6 of 6 | SequenceLearner, SuggestionEngine and SequenceStats added; move storage to SQLite; record delays between actions. |
| Nov 25 | Sprint 2 Check-In | 6 of 6 | Full working build due Nov 29; unit tests due Nov 30; then bug fixes, validation, window checking and settings. |
| Dec 2 | Project Wrap-Up Planning | 3 of 6 (Nick, Ginnie, Tyrone absent) | Remaining FRs (FR2, FR8, FR9, FR12, FR15, NFR1) assigned; learning architecture rework; replay speed dropped; documentation split. |

## Sprint 1 Minutes

| Date | Member | Done | Next | Blockers |
|---|---|---|---|---|
| Oct 22 | Nick | Finished Action, ActionType and Sequence; opened PR [[#21](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/21)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/21) and a stacked Sequence PR ([[#22](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/22)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/22)). | Get both reviewed and merged so others can start; begin InputTracker and set up JNativeHook. | Waiting on review of [[#21](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/21)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/21); need to decide how to add JNativeHook to the repo. |
| Oct 22 | Ginnie | Met with the group to plan the Sprint 1 demo; reviewed Action and Sequence with suggestions. | — | None. |
| Oct 23 | Nick | Addressed Ginnie's review (null checks, read-only `getActions()`, renamed counter methods). Both PRs approved and merged. | Start InputTracker. | JNativeHook setup still undecided. |
| Oct 23 | Tyrone | Read the plan and meeting notes. | Take `stop()` for ReplayEngine; the professor approved presenting his part later. | Traveling with limited internet until Nov 2. |
| Oct 23 | Marvin | Wrote the Oct 21 meeting notes; wrote SequenceStore (save and getSequences) and opened PR [[#24](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24). | Start the product backlog (user stories). | None. |
| Oct 24 | Colin | Wrote Main, Controller and part of ReplayEngine (PR [[#25](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25)). | Review Marvin's PR [[#24](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24). | None. |
| Oct 24 | Marvin | Reviewed Colin's PR [[#25](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25) and left comments. | Product backlog. | Waiting on review of [[#24](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24). |
| Oct 25 | Colin | Approved [[#24](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24); finished ReplayEngine in [[#25](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25). | Review [[#26](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/26)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/26) and [[#27](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/27)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/27). | Waiting on review of [[#25](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25). |
| Oct 25 | Ginnie | Finished PatternDetector and opened its PR ([[#29](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/29)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/29)). | — | — |
| Oct 25 | Nick | Team chose Maven; added pom.xml with JNativeHook (merged). Added JavaFX for NotifPopup ([[#28](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/28)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/28)); updated InputTracker ([[#27](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/27)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/27)) from review and tested right-clicks. | — | None. |
| Oct 26 | Madeline | Built the notification system; set the Java 17 baseline; moved PatternDetector into `src/`; added `.gitignore` for IntelliJ. | — | None (Linux support works so far). |

## Sprint 2 Minutes

| Date | Member | Done | Next | Blockers |
|---|---|---|---|---|
| Nov 9 | Tyrone | Finished his Sprint 1 recording and tested `stop()`; opened PR [[#33](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/33)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/33). | — | None. |
| Nov 16 | Nick | Added the delay between actions and the active window title to Action, InputTracker and Sequence; fixed right Shift/Ctrl/Alt recording as unknown keys; added JNA. Opened PR [[#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36) and reviewed Colin's SQL PR [[#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35) (changes requested). | — | Waiting on review of [[#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36). |
| Nov 20 | Nick | Addressed Colin's review on [[#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36): moved counters to SequenceStats, added the SQLite driver, added `isKeyboardIdle()`. | — | Waiting on re-review of [[#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36). |
| Nov 21 | Marvin | Caught up on PRs [[#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)–[[#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37); planned SequenceLearner around the SequenceStore methods. | Start SequenceLearner on a new branch and open a draft PR. | Won't compile until [[#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35) and [[#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36) merge; waiting on Ginnie's SuggestionEngine PR to be reopened for review. |
| Nov 22 | Marvin | Added the SequenceLearner class, minimum length and duplicate check. | Save new sequences, then open the PR. | Needs [[#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35) merged. |
| Nov 22 | Colin | Approved [[#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36), reviewed [[#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37), updated [[#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35) from review comments. | — | Needs [[#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37) merged for the new PatternDetector constructor. |
| Nov 24 | Tyrone | Added the held-key check, moved longest-match selection into Controller, and tested that only the remaining actions replay ([[#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)). | Start replay timing. | Waiting on re-review of [[#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37). |
| Nov 24 | Marvin | Finished SequenceLearner and opened PR [[#40](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/40)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/40); reviewed Ginnie's PR [[#39](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/39)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/39). | — | Waiting on review of [[#40](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/40)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/40). |
| Nov 25 | Madeline | Started the settings page and NotifPopup fixes. | — | Scheduling. |
| Nov 28 | Ginnie | Worked on SuggestionEngine logic fixes. | Continue SuggestionEngine. | — |
| Dec 5 | Nick | Reworked SequenceLearner to learn from the input stream (saves new sequences, increments occurrences for repeats); added `getRecentActions()` to InputTracker; reviewed [[#47](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47) and opened [[#48](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48). | — | [[#48](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48) depends on [[#47](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47); Controller still needs the `learn()` call. |
| Dec 5 | Ginnie | Started the Final Project Documentation doc. | — | Heavy homework load. |
| Dec 6 | Ginnie | Built the wiki: sprint plans, contributors, AI use and product backlog. | — | — |
| Dec 6 | Tyrone | Confirmed [[#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37) and [[#43](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/43)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/43) are in main; replay works in Word without the stop window. Found that stopping during a delay releases Shift and skips the next letter. | Window check (FR8/FR9) and stop hotkey. | Needed the window to compare against, the stop key and the merge deadline (answered by Colin on Dec 7). |
| Dec 6 | Nick | Addressed review on [[#48](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48) and tested it together with [[#47](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47). | — | Waiting on approval of [[#48](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48)](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48). |