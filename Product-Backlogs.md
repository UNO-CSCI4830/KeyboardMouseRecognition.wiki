| ID | User Story | Priority | Points | Sprint | Status | PR Links |
| --- | --- | --- | --- | --- | --- | --- |
| FR1 | As a user, I want my keyboard and mouse inputs recorded during work sessions, so the system can learn which tasks I repeat. | 1 | 5 | 1 | Implemented | [Issue #1](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/1)|
| FR2 | As a user, I want to toggle recording on and off, so I control when my actions are captured. | 1 | 3 | 2 (Part 2) | Implemented | [Issue #2](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/2) |
| FR3 | As a user, I want the system to analyze my stored actions for common workflows, so only worthwhile automations are suggested. | 1 | 8 | 2 | Implemented | [Issue #3](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/3) |
| FR4 | As a user, I want to see a visual description of the automation before it runs, so I know exactly what it will do. | 3 | 5 | 1–2 | Implemented | [Issue #4](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/4)|
| FR5 | As a user, I want my actions stored locally as sequences, so they can be analyzed later without leaving my computer. | 1 | 5 | 1 (in-memory), 2 (SQLite) | Implemented| [Issue #5](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/5)|
| FR6 | As a user, I want the system to detect multi-step sequences I repeat, even when my timing varies, so it can offer to automate them. | 1 | 8 | 1–2 | Implemented | [Issue #6](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/6)|
| FR7 | As a user, I want to approve or dismiss an automation suggestion without it taking focus from my application, so I can stay in my workflow. | 1 | 3 | 1, 2 (popup fix) | Implemented| [Issue #7](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/7)|
| FR8 | As a user, I want the system to check that the expected window is active before playback, so automation never runs in the wrong application. | 2 | 3 | 2 (Part 2) | Implemented | [Issue #8](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/8) |
| FR9 | As a user, I want the system to confirm the window is still active after I approve, so playback doesn't desynchronize. | 2 | 3 | 2 (Part 2) | Implemented | [Issue #9](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/9) |
| FR10 | As a user with strain injuries or limited mobility, I want the remaining recorded actions performed for me after I approve, so I can avoid repetitive input. | 1 | 5 | 1, 2 (stop) | Implemented | [Issue #10](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/10) |
| FR11 | As a user, I want the system to track which window my actions belong to, so recorded workflows are tied to the right application. | 2 | 5 | 2 | Implemented | [Issue #11](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/11) |
| FR12 | As a user with limited mobility, I want hotkeys to approve, dismiss, and stop automations, so I can control them without the mouse. | 2 | 3 | 2 (Part 2) |Implemented | [Issue #12](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/12) |
| FR13 | As a user, I want the system to recognize when I start a known sequence and prefer the longest match, so suggestions are accurate. | 1 | 5 | 1–2 | Implemented | [Issue #13](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/13)|
| FR14 | As a user, I want my past approvals and dismissals to shape future suggestions, so I see fewer prompts I don't want. | 2 | 5 | 2 | Implemented  | [Issue #14](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/14) |
| FR15 | As a user, I want a settings panel for options like repeat threshold and hotkeys, so I can tailor the tool to how I work. | 3 | 5 | 2 (Part 2) | Partial — Settings includes threshold controls, but hotkeys aren’t configurable | [Issue #15](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/15)|


***

| ID | User Story | Priority | Points | Sprint | Status | PR Links |
| --- | --- | --- | --- | --- | --- | --- |
| NFR1 | As a user, I want my recorded data protected with a password-protected local database, so sensitive inputs stay private. | 2 | 5 | 2 (Part 2) | Not implemented: password-protected/encrypted database not found | [Issue #16](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/16) |
| NFR2 | As a new user, I want the program to work right away without a demo, so I can start using it immediately. | 1 | 3 | 2 | Partial: the app starts tracking, but onboarding and installation need work | [Issue #17](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/17) |
| NFR3 | As a developer or tester, I want each component to have a clear job and be testable, so problems are easy to find and fix. | 1 | 5 | 1, 2 (unit tests) | Implemented | [Issue #18](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/18) |
| NFR4 | As a user, I want the program to run on Windows 11 (23H2) with standard keyboards, mice, multiple monitors, and everyday apps, so it works on my setup. | 2 | 3 | 2 | Implemented| [Issue #19](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/19) |
| NFR5 | As a user, I want average CPU usage under 5%, so the tool doesn't slow my computer. | 3 | 3 | 2 | Implemented | [Issue #20](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/issues/20)|


***

## Code Reviews / Pull Requests

| PR | Title | Opened By | State |
| --- | --- | --- | --- |
| [#21](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/21) | Add Action and ActionType | Wevday1 | Merged |
| [#22](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/22) | Add Sequence | Wevday1 | Merged |
| [#23](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/23) | Rename ActionType.Java to ActionType.java | Wevday1 | Merged |
| [#24](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/24) | Add SequenceStore | m-bakar-0 | Merged |
| [#25](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/25) | Initial controller architecture and startup flow | Colphon | Merged |
| [#26](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/26) | Add Maven pom.xml with JNativeHook | Wevday1 | Merged |
| [#27](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/27) | Add files via upload | Wevday1 | Merged |
| [#28](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/28) | Add JavaFX dependency | Wevday1 | Merged |
| [#29](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/29) | Basics for tracking and detecting repeated actions | GWalton2004 | Merged |
| [#30](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/30) | Main replay engine | Colphon | Merged |
| [#31](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/31) | Added minimum length | GWalton2004 | Merged |
| [#32](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/32) | Prevent recording input during the notification popup | Colphon | Merged |
| [#33](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/33) | Add replay stop functionality | tyronemjohnsonii | Merged |
| [#34](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/34) | Added schema.sql and updated SequenceStore | Colphon | Closed, not merged |
| [#35](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/35) | SQL branch | Colphon | Merged |
| [#36](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/36) | Add delay and window info to Action/Sequence/InputTracker | Wevday1 | Merged |
| [#37](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/37) | Collect matching sequences in PatternDetector | tyronemjohnsonii | Merged |
| [#38](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/38) | Suggestion engine and sequence stats | GWalton2004 | Closed, not merged |
| [#39](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/39) | Add SuggestionEngine sequence ranking | GWalton2004 | Merged |
| [#40](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/40) | Adds SequenceLearner | m-bakar-0 | Merged |
| [#41](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/41) | Updated SuggestionEngine Logic | GWalton2004 | Closed, not merged |
| [#42](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/42) | Updated SuggestionEngine | GWalton2004 | Merged |
| [#43](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/43) | Use recorded delays during replay | tyronemjohnsonii | Merged |
| [#44](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/44) | Merge main onto settingspage testing branch | MaddieMewmews | Merged |
| [#45](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/45) | Add settings page, system tray icon, and popup input pause | MaddieMewmews | Open |
| [#46](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/46) | Remove lastSuggested and lastApproved | m-bakar-0 | Merged |
| [#47](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/47) | Added learning architecture to storage | Colphon | Merged |
| [#48](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/48) | SequenceLearner learns from input stream; add getRecentActions | Wevday1 | Merged |
| [#49](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/49) | Batch saves and WAL | Wevday1 | Merged |
| [#50](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/50) | Testing current tests for SequenceStore in branch with current code. | Colphon | Merged |
| [#51](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/51) | Adding unit tests to test branch | Colphon | Merged |
| [#52](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/52) | merge into test branch | Colphon | Merged |
| [#53](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/53) | Marvin unittest merge into test branch. | Colphon | Merged |
| [#54](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/54) | Add very basic INSTALL.md documentation | MaddieMewmews | merged |
| [#55](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/55) | Adding unit tests to default branch. | Colphon | Merged |
| [#56](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/56) | Add SRS and README | m-bakar-0 | merged |
| [#57](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/57) | Finalize SettingsPage merge | MaddieMewmews | Merged |
| [#58](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/58) | Check active window before replay | tyronemjohnsonii | Merged |
| [#59](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/59) | Implemented listener to recognize hotkeys. | Colphon | Merged |
| [#60](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/60) | add darkmode tray icon | MaddieMewmews | merged |
| [#61](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/61) | Codebase now supports being installed via .MSI | MaddieMewmews | merged |
| [#62](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/62) | Fix sequence matching for the typing speed and also click position | Wevday1 | Merged |
| [#63](https://github.com/UNO-CSCI4830/KeyboardMouseRecognition/pull/63) | Settings hotkeys, Encryption Support, Basically *EVERYTHING* | MaddieMewmews | Merged |