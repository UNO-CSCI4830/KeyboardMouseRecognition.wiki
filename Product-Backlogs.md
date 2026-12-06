Each requirement is written as a user story: As a [user role], I want to [goal], so I can [reason].

Priority comes from the SRS (1 = highest, 3 = lowest).
Story points estimate effort on a 1–8 scale (1 = trivial, 8 = very large).
Sprint shows where the work was planned, based on our sprint plans.

***

| ID | User Story | Priority | Points | Sprint | Status |
| --- | --- | --- | --- | --- | --- |
| FR1 | As a user, I want my keyboard and mouse inputs recorded during work sessions, so the system can learn which tasks I repeat. | 1 | 5 | 1 | |
| FR2 | As a user, I want to toggle recording on and off, so I control when my actions are captured. | 1 | 3 | 2 (Part 2) | |
| FR3 | As a user, I want the system to analyze my stored actions for common workflows, so only worthwhile automations are suggested. | 1 | 8 | 2 | |
| FR4 | As a user, I want to see a visual description of the automation before it runs, so I know exactly what it will do. | 3 | 5 | 1–2 | |
| FR5 | As a user, I want my actions stored locally as sequences, so they can be analyzed later without leaving my computer. | 1 | 5 | 1 (in-memory), 2 (SQLite) | |
| FR6 | As a user, I want the system to detect multi-step sequences I repeat, even when my timing varies, so it can offer to automate them. | 1 | 8 | 1–2 | |
| FR7 | As a user, I want to approve or dismiss an automation suggestion without it taking focus from my application, so I can stay in my workflow. | 1 | 3 | 1, 2 (popup fix) | |
| FR8 | As a user, I want the system to check that the expected window is active before playback, so automation never runs in the wrong application. | 2 | 3 | 2 (Part 2) | |
| FR9 | As a user, I want the system to confirm the window is still active after I approve, so playback doesn't desynchronize. | 2 | 3 | 2 (Part 2) | |
| FR10 | As a user with strain injuries or limited mobility, I want the remaining recorded actions performed for me after I approve, so I can avoid repetitive input. | 1 | 5 | 1, 2 (stop) | |
| FR11 | As a user, I want the system to track which window my actions belong to, so recorded workflows are tied to the right application. | 2 | 5 | 2 | |
| FR12 | As a user with limited mobility, I want hotkeys to approve, dismiss, and stop automations, so I can control them without the mouse. | 2 | 3 | 2 (Part 2) | |
| FR13 | As a user, I want the system to recognize when I start a known sequence and prefer the longest match, so suggestions are accurate. | 1 | 5 | 1–2 | |
| FR14 | As a user, I want my past approvals and dismissals to shape future suggestions, so I see fewer prompts I don't want. | 2 | 5 | 2 | |
| FR15 | As a user, I want a settings panel for options like repeat threshold and hotkeys, so I can tailor the tool to how I work. | 3 | 5 | 2 (Part 2) | 


***

| ID | User Story | Priority | Points | Sprint | Status |
| --- | --- | --- | --- | --- | --- |
| NFR1 | As a user, I want my recorded data protected with a password-protected local database, so sensitive inputs stay private. | 2 | 5 | 2 (Part 2) | |
| NFR2 | As a new user, I want the program to work right away without a demo, so I can start using it immediately. | 1 | 3 | 2 | |
| NFR3 | As a developer or tester, I want each component to have a clear job and be testable, so problems are easy to find and fix. | 1 | 5 | 1, 2 (unit tests) | |
| NFR4 | As a user, I want the program to run on Windows 11 (23H2) with standard keyboards, mice, multiple monitors, and everyday apps, so it works on my setup. | 2 | 3 | 2 | |
| NFR5 | As a user, I want average CPU usage under 5%, so the tool doesn't slow my computer. | 3 | 3 | 2 | |

