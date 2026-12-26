# Roadmap

Kept in step with the [issues](https://github.com/nntokyo/cmds/issues). Last updated: 2026-12-26.

## In progress

- Performance (#1155): the aim is 2 % CPU or less on average with no agent at work (0.171.0: 3.2 %)
- iPhone app 0.171.0: submitted, waiting for App Store review (the declared age range where the system requires it, #1263; chat formatting, #1028; slower reconnecting to a Mac that ends each connection, #1229)

## Next

- Feedback from inside cmds as an issue (#1352)
- Easier daily work, first part: short stalls are recorded (#1353), TypeScript files open as source (#1354), a click goes to the pane that waits (#1355), changes and pull request open from the sidebar (#1356)
- Second part: agents resume two at a time (#1357), kinds of attention (#1358), paths open at their line (#1359)
- Later: #1360, #1361, #1362, #1363, #1364, #1365, #1366, #1367, #1368, #1369
- Browser: an agent's sign-in never confirms something else (#1348) and leaves unclear pages alone (#1350); kept sign-ins that were renewed last 7 more days (#1349)
- Browser: sign in with a saved password without a person, on sites a person allowed (#1342)
- Login Profiles: the question before removing says that it cannot be undone (#1344)
- Sessions started in the home folder come back after a restart (#1345)
- iPhone chat, merged, waiting for the next iPhone version: a time limit for a message on its way (#1281), answering a question in your own words (#1282), VoiceOver labels (#1283)
- Own terminal engine without GhosttyKit (#1047): stages 1–3 are done, stage 4 is in development builds; next, the speed of coloured and Japanese output

## Under consideration

- Agent panes: switch between the CLI and a chat view (#593): Claude Code (0.70.0), Antigravity and attachments (0.71.0) shipped; agy's numbered questions as buttons (checked, 0.71.1); Codex built but off until checked with the real Codex (its account is at its usage limit until early January)
- VS Code support (#592): after the Windows version; scope (extension with the agents view, cmds MCP tools, session resume) to be designed then
- Windows version in Rust; cmds moves to the Rust version later (#560). First version: terminal and agents, a coordinator view and job distribution across PCs, browser and previews. Not urgent (decided 2026-12-11): Mac work first, design in spare time

## Released recently

- 0.173.2 (2026-12-26): safer sign-ins by agents with a saved password (#1343, done)
- 0.173.1 (2026-12-26): a site's short sign-ins are carried over an update together or not at all (#1338, done), note no longer counts as signed in for visitors (#1335, done)
- 0.173.0 (2026-12-26): temporary browser data, no login profile per check (#1331, done)
- 0.172.2 (2026-12-26): removing a login profile (#1325); short sign-ins over an update (#1314); waiting text says why (#1320)
- 0.172.1 (2026-12-25): the terminal's files are in the app again (#1315); sending text (#1305); long chats (#1280, #1297); slow answers of macOS (#1291, #1301, #1311, #1312); browser (#1286, #1306); isolated instances (#1298); a new version goes out in groups (#1302)
- 0.172.0 (2026-12-25): the main window in Light or as the system (#1106, done); panes keep their output after a font change (#1290, done); shorter stops in long chats (#1280, more to come); the Mac's part of #1281 to #1283
- 0.171.2 (2026-12-24): new terminals with a light and dark theme pair (#1288, done), listing the workspaces at half the processor time (#1155), questions and snapshots of what is not shown (#1274, done)
- 0.171.1 (2026-12-24): pages an agent works on keep drawing (#1270, #1273, done)
- 0.171.0 (2026-12-24): performance #1155 (#1236, #1264, #1267, done); own terminal engine in development builds (#1047: #1238–#1262)
- 0.170.0 (2026-12-24; includes 0.169.1, which was not released): performance #1155 (#1221, #1223, #1225, #1227, done); limits and waits without an end (#1209 previews, #1216, #1217, #1229, #1230, #1232, done); own terminal engine in development builds (#1205, #1213, #1208)
- 0.169.0 (2026-12-23): loops without an end stop, with a design section and a check in every CI run (#1209, more mechanisms to look at); dark theme of a light/dark pair (#1198, done); sidebar tooltips (#1185, done)
- 0.168.0 (2026-12-22): performance #1155 round 3 (#1170, #1171, #1172, #1173, #1179, done); hidden terminals at their shown size (#1175, #1182, done); early Codex hooks (#1162, done); sidebar width at a covered launch (#1181, done). Next: sidebar agent tooltips made when shown (#1185).
- 0.167.0 (2026-12-21): performance #1155 round 2: lighter agent status reports (#1165, done); isolated test instances no longer autosave window frames or table columns (#1163, done). Next: Codex hooks before the first scan (#1162).
- 0.166.0 (2026-12-21): integrated dashboard (#1152); performance #1155 first round: console/dashboard times by the minute (#1156), menu bar spinner (#1157), less work while unseen (#1158). Next: `agent.claude_status` main-thread cost (#1155), Codex hooks before the first scan (#1162), isolated frame autosave (#1163).
- 0.165.0 (2026-12-21): chat view (#1028) item 12 part 1 (zoom at the bottom, lazy code buttons). Next: bound the drawn messages (switching after a long Show Earlier, ~2.8 s at 1,600), scope decision with the CEO.
- 0.164.0 (2026-12-21): chat view (#1028) items 5, 6, 9: copy ranges, find behind Show Earlier, screen commands in the CLI; #1143 fixed. Next: item 12 (long-chat resize/zoom/session-switch cost, being measured).
- 0.163.0 (2026-12-20): chat view (#1028) items 4, 10, 11: typing after selection, long output start+end, output copy button; follow-up edge cases #1143
- 0.162.0 (2026-12-20): no keychain dialog from NVIDIA key checks; own key item for Dev and test instances (#1135); Timeline lane names for local-model agents (#1136)
- 0.161.0 (2026-12-20): local models step 3 and 4: console chat with a local model, agents on a local model (#1121)
- 0.160.0 (2026-12-20): console sidebar with Chat, Workspaces and Timeline (#1118), Reopen Closed Workspace, Issues pane (#1119), local models (#1121), chat view (#1028), Light-mode colours (#1129)
- 0.159.0 (2026-12-19): terminal link opening security fix (#1110); engine links (#1047)
- 0.158.0 (2026-12-19): Agent Turns window with cost per turn (#1096, done); engine viewport keys and drag autoscroll (#1047)
- 0.157.0 (2026-12-19): checkpoints, recent steps, first-run chooser (#1096); devices energy saver (#1097); per-account Claude limits (#1095); engine scrolling (#1047)
- 0.85.0 (2026-12-15): multi-line replies from the menu bar, assistant and phone in one piece (#765, #767)
- 0.86.0 (2026-12-15): schedules with a pane gone for a day are turned off, with a note (#770, #772)
- 0.87.0 (2026-12-16): account switches pass the folder trust question; continue sessions from Recent Sessions (#775, #777)
- 0.88.0 (2026-12-16): finished schedules cleared after 30 days; proposals at the limit saved off (#780, #782)
- 0.89.0 (2026-12-16): other-account session question fails a run at once; limit error suggests adding off (#785, #787)
- 0.90.0 (2026-12-16): sessions resume under their owner's account after a restart; expired sign-in fails a run (#790)
- 0.91.0 (2026-12-16): owner-account move limited to sign-in owner records (#794)
- 0.92.0 (2026-12-16): failed sign-ins shown on accounts and skipped by automatic switches (#797)
- 0.93.0 (2026-12-16): person-only schedule failures notified once, again every 12 hours (#801)
- 0.94.0 (2026-12-16): schedules waiting on a person shown in the list, window and doctor (#804)
- 0.95.0 (2026-12-16): doctor skips schedules you turned off and past one-time ones (#807)
- 0.96.0 (2026-12-16): CLI hint when a pane id is given for a workspace (#810)
- 0.97.0 (2026-12-16): schedule add hint for stray words (#813)
- 0.98.0 (2026-12-16): past numbered prompt above the input box is no question (#818)
- 0.99.0 (2026-12-16): unknown-option hints in the CLI (#821)
- 0.100.0 (2026-12-16): queue hold reasons split (#824)
- 0.101.0 (2026-12-16): cmds read --lines (#827)
- 0.102.0 (2026-12-16): Bluetooth sync backs off after an hour of failures (#830)
- 0.103.0 (2026-12-16): cmds wait --lines (#833)
- 0.104.0 (2026-12-16): orchestration phase 1, team board (#839 of #838); next: Codex/agy error rules, phase 2 orders and answers
- 0.105.0 (2026-12-16): orchestration phase 2 part 1, team send with records and checks (#846 of #838); next: answering question prompts, other agent CLIs and terminals in the queue
- 0.106.0 (2026-12-16): orchestration phase 4 part 1, error stalls (#849 of #838); next: question answers, other CLIs in the queue, recovery rules
- 0.107.0 (2026-12-16): diagrams part 1, roadmaps and mind maps in the preview (#853 of #852); next: ER diagrams (#854), account switches (#858)
- 0.127.0 (2026-12-17): #919 tag handover to resumed panes (#946) and notification permission (#947): every #919 audit item done except SSH keepalive (on hold); next: #861, #838 stages 3–4 (blocked on captured screens)
- 0.128.0 (2026-12-17): #852 phase 3 (map edits #950, `--every` #951) and #861 devices on the team board (#949); next: pane title-bar buttons, #852 phase 4, #861 taps/Flutter reload
- 0.129.0 (2026-12-17): #953 title-bar buttons for the focused pane (owner request; three reviews); next: #852 phase 4, #861 taps/Flutter reload
- 0.130.0 (2026-12-17): #852 phase 4 map actions (confirm sheet, team.send) and a preview link-target hardening; next: team map order links, #861 taps/Flutter reload
- 0.131.0 (2026-12-18): #861 done (device view taps/swipes, Flutter hot reload), #852 done (team map order links), #919 done (SSH no-answer bar instead of keepalive options); next: #841 other agent CLIs in the queue, #838 answers once real question screens are captured
- 0.132.0 (2026-12-18): #838 phase 2 `team answer` (opt-in setting, verified caller, label-bound choice), #962 question options picked with the cursor; next: #965 raw-send peer check, #838 survey dismissal once its screen is captured
- 0.135.0 (2026-12-18): #972 board idle "for" across unseen turns
- 0.136.0 (2026-12-18): #977 ">200k" after /clear; #975 site update script
- iPhone 0.143.0 (uploaded 2026-12-18, submission pending): #593 chat; #999 Show Earlier not stuck after a Mac error; #1007 a second file waits for the one on its way (PreviewFileTests)
- 0.150.0 (2026-12-18): #1028 chat batch 2 (Stop, cannot-pick note). Phone chat fixes (#1029, #1035) wait for the next companion build. Dashboard #1036 on hold until after 12/21.
- 0.151.0 (2026-12-19): #1028 items 5, 6 (Mac keyboard answers, VoiceOver) and 9 (phone reply blocks, next companion build). Rest of #1028 and dashboard #1036 paused until the usage reset (2026-12-21 05:00).
- 0.152.0 (2026-12-19, owner's direct requests): Dashboard #1036 (Window › Dashboard, ⇧⌘0); browser_upload / MCP up to 1 GB #1041 (staging folder, no-follow opens + clones after an agy security review).
- 0.153.0 (2026-12-19, CEO urgent): #1044 account switch never leaves Claude Code at the other-account question; `accounts switch --cancel`.
- 0.154.0 (2026-12-19, owner's direct requests): #1045 schedules window (multi-select, search, sort, keys, menu, Duplicate); #1028 unsent chat message recalled with Up.
- 0.155.0 (2026-12-19): #1028 chat view kept across a session change in the pane.
- 0.156.0 (2026-12-19): #1056 removing several schedules needs a click and names them; Edit › Undo puts back what the removal took.
- 0.149.0 (2026-12-18): #1028 chat UX batch 1 (Mac draft, Esc, queued messages); phone part waits for the companion build
- 0.148.0 (2026-12-18): #1024 schedule history keeps each schedule's last run
- 0.147.0 (2026-12-18): #1021 phone pick result says why nothing was pressed
- 0.146.0 (2026-12-18): #1018 command panes seen as their agent; agy question picks (#593 agy check done); #1016
- 0.145.0 (2026-12-18): #1013 a file request waits for the file on its way
- 0.144.0 (2026-12-18): #1010 closing a pane stops its file on the way to the phone
- 0.143.0 (2026-12-18): #1004 sync errors name every request
- 0.142.0 (2026-12-18): #1001 sync errors name their request; #999 and #997 phone chat Show Earlier
- 0.141.0 (2026-12-18): #993 team order sender from the calling process (found in the usage review of the 12/16–18 features)
- 0.140.0 (2026-12-18): #593 iPhone chat view, Mac side (sync feature `chat`); companion upload next, its App Store processing check and submission wait for an App Store Connect sign-in (HUMAN-ONLY); #990 reply panel fit
- 0.139.0 (2026-12-18): UI check of the 12/16–18 screens: #985 reply-panel choices wrap, #987 device view named by device; next: #593 iPhone chat view (non-Codex remainder)
- 0.138.0 (2026-12-18): #841 the pane queue and schedules type into the Antigravity CLI (screen-read, long messages, list-opening text refused)
- 0.137.0 (2026-12-18): #980 restarts restore one-time jobs and background waits (wake-up schedules)
- 0.134.0 (2026-12-18): #969 read note when a pane has no scrollback; #838 survey: heading found, dismissal still waits for a captured screen
- 0.133.0 (2026-12-18): #965 raw-send peer check (security); next: #838 survey dismissal once its screen is captured
- 0.126.0 (2026-12-17): #841 shell commands in the pane queue (libghostty patch 0003 prompt state); #942 panes kept when their shell is cut off under an agent (from a lost-workspaces incident); next: #838 stages 3–4, #861, #855
- 0.125.0 (2026-12-17): #919 fourth release: device live view resume, CLI connect errors, page dialogs and downloads for agents, own status-line explanation, stall notice without its pane; #919 left: SSH keepalive (on hold); next: #841 prompt state from libghostty for queued shell commands
- 0.124.0 (2026-12-17): #919 third release: image zoom in previews, VoiceOver for pane tabs, keyboard split resize, settings.json errors in the person's language; next for #919: device live view resume, agent-click dialogs and downloads, CLI permission errors
- 0.123.0 (2026-12-17): #919 second release: Codex limit hold, resume launch flags, Codex turn errors, closed-pane queue cleanup; next for #919: image zoom in previews, VoiceOver for pane tabs, keyboard split resize
- 0.122.0 (2026-12-17): #919 overlooked cases and design, first release: close/quit confirmation, queue refuses unreadable agents, person-typing hold, preview encodings, design polish; next for #919: Codex limits in the queue/board, turn errors for Codex and agy, resume flags, image zoom, VoiceOver for pane tabs
- 0.121.0 (2026-12-17): Android input from agents (`device ui/tap/swipe/type/key`) and the `device-check` skill (#861 release 2); AVD API level fix (#914); next for #861: taps from the device pane, devices on the team board
- 0.120.0 (2026-12-17): `cmds roadmap` and `cmds team map` (#852 phase 2); device screen recording and a live Android check (#861; left: a live .apk install); next: `team answer` and the survey dismissal (#838) wait for captured screens
- 0.119.0 (2026-12-17): `cmds er` for SQLite, SQL, migrations, Prisma and Rails (#855 done); recovery rule for API/network errors (#904) and the orchestrate skill (#838 phases 3-4 in part); next: roadmap/team map (#852), #838 remaining, #861 emulator, #865 rest
- 0.118.0 (2026-12-17): settings.json keys copied one by one, CLI and Settings sheet (#858 done); next: #838 phases 3-4, `cmds er` (#855), roadmap/team map (#852)
- 0.117.0 (2026-12-17): Share Configuration stage 1 and its Settings sheet (#858); long slash commands refused by the queue (#895); next: settings.json keys picked one by one (#858), #838 phases 3-4, `cmds er` (#855)
- 0.116.0 (2026-12-17): #858 section 7-8 done (schedules into limited panes, order checks after a limit, account-question summary); next: Share Configuration (#858), #838 phases 3-4, `cmds er` (#855)
- 0.115.0 (2026-12-17): every pane of a limited account moves together, queued work held (#858 part 2), team board `switching` state (#858 part 3); refactoring #879 done; next: #858 remaining (schedule runs into a limited pane, stoppedAtLimit, Share Configuration), `cmds er` (#855)
- 0.114.0 (2026-12-17): interactive ER diagrams (#878), account switch waits for background commands (#858 third, part 1); next: refactoring (#879), #858 remaining parts, `cmds er` (#855)
- 0.113.0 (2026-12-17): ER diagrams (#854); next: #858 third release (background-command wait in progress), `cmds er`/roadmap generation (#855)
- 0.112.0 (2026-12-16): opt-in automatic compaction (#865 part 2, closes #865); next: ER diagrams (#854), #858 third release, `cmds er`/roadmap generation (#855)
- 0.111.0 (2026-12-16): resuming phase, lineage and both account-question wordings (#858 second release); next: opt-in automatic compaction (#865 part 2), #858 third release, ER diagrams (#854)
- 0.110.0 (2026-12-16): read-only configuration check across Claude accounts (#858); next: the resuming phase and lineage (#858), opt-in automatic compaction (#865 part 2), ER diagrams (#854)
- 0.109.0 (2026-12-16): simulators and emulators, first scope (#861); context use on the team board (#865, part 1); next: opt-in automatic compaction (#865 part 2), the configuration check (#858), ER diagrams (#854)
- 0.108.0 (2026-12-16): account switches, first part (#858); next: device simulators (#861), the configuration check and resuming phase (#858), ER diagrams (#854)
- 0.84.0 (2026-12-15): multi-line agent instructions in one piece (#762), terminal_send enter only (#760)
- 0.83.0 (2026-12-15): end date in the editor (#753), rendering during long agent calls (#755), closed-pane hints (#757)
- 0.82.0 (2026-12-15): schedule end dates (#750), clearer agent tool errors (#748)
- 0.81.0 (2026-12-15): browser navigate waits for the page (#743), large snapshots reach agents (#745)
- 0.80.0 (2026-12-15): busy-agent prompts kept for their pane (#738), schedule limit counts only those on (#740), ambiguous workspace-title targets reported (#736)
- 0.79.0 (2026-12-15): pane tags that survive restarts, `cmds tag` (#733); continue runs supersede (#731)
- 0.78.0 (2026-12-15): schedules hand over when the agent stays busy (#728), 30 min not 12 h on a missing input box (#726); account switch: unshared conversations kept (#724), no continue for never-used sessions (#722)
- 0.77.0 (2026-12-15): schedules whose pane is gone are shown and notified once, `cmds schedule edit ID --pane P` retargets (#717); input box under a long session name (#719)
- 0.76.0 (2026-12-15): chat view / list with plugin commands and full-width ／ (#712); dSYMs kept per release and scripts/symbolicate-hang.py (#714)
- 0.75.1 (2026-12-15): main-thread work measured with 10–30 agent panes (#689); the usage-limit scan, its largest part, cut from 14 to 2.5 ms/s at 30 panes; scripts/perf repeats the measurement
- 0.75.0 (2026-12-15): chat view Esc stops the agent (#692), Up/Down message history (#693), reading position kept across Show CLI (#695), slash command completion (#694), copy buttons (#696), jump to newest (#698), Edit/Write as coloured diffs (#697), pasted images (#699), thinking (#700), message times (#701), Markdown export (#702)
- 0.74.0 (2026-12-15): chat view lists (#677) and quotes (#679), find with ⌘F (#686), text size with ⌘+/⌘−/⌘0 (#687), Show All for long tool output (#685), too-wide tables as records (#681), colours in reply code blocks (#682), code under list items and quotes (#683), copy as Markdown (#684)
- 0.73.0 (2026-12-14): chat view code blocks and headings (#672), tables (#674), colours after combining marks stay in place (#667)
- 0.72.0 (2026-12-14): chat view tool output in its terminal colours (#667), from-session converts evenly listed minutes (#666), input-box failure reason (#663), admin password dialogs not recorded as hangs (#664)
- 0.71.1 (2026-12-14): schedules and the chat view type into a named Claude Code session again (#659)
- 0.71.0 (2026-12-13): chat view for Antigravity (agy) panes, files and images attached in the chat view (#593)
- 0.70.0 (2026-12-13): View › Show as Chat for Claude Code panes (#593)
- 0.69.0 (2026-12-12): menu bar spinner redraws a third less often (#644), full-width colons in Japanese Settings (#641)
- 0.68.0 (2026-12-12): menu bar spinner stops while nobody can see it (#638)
- 0.67.0 (2026-12-12): assistant volume setting (#631), sample sentence after a voice/rate/volume change (#634)
- 0.66.0 (2026-12-12): assistant says when cmds moved a session to another account (#623); fixes: download Cancel (#625), empty Custom User Agent (#627)
- 0.65.0 (2026-12-12): usage-limit announcement covers Codex (#620), assistant Settings sections (#617)
- 0.64.0 (2026-12-12): assistant announces agents done and usage limits, morning/evening summaries, all opt-in; completes #243 phase 2 (#610, #612, #614)
- 0.63.0 (2026-12-12): assistant dictation ⌃⌥⌘D (#607), announce any waiting agent (#605), Settings stays on screen (#603)
- 0.62.1 (2026-12-11): Settings window edges really resize (#600)
- 0.62.0 (2026-12-11): resizable Settings window (#597), cmds doctor notes agy panes not reporting (#595)
- 0.61.0 (2026-12-11): Antigravity (agy) sessions resumed after restarts (#590)
- 0.60.0 (2026-12-11): video editing, agents see a video, WebVTT, GIF clips, trim every clip and fixes (#568, #570, #572, #574, #576, #579, #581, #583, #586)
- 0.59.1 (2026-12-11): video editing fixes, HDR with text and quitting during an export (#565)
- 0.59.0 (2026-12-11): video editing in preview panes, for agents (MCP) and the CLI (#562)

- 0.58.0 (2026-12-10): design skills, basic and detailed design documents (#558)
- 0.57.0 (2026-12-10): passkey guard for browser panes, ready before Apple grants the passkey entitlement (#162)
- 0.56.0 (2026-12-09): MCP tools for agents, assistant read-out, schedule proposals, workspaces and groups (#551); JSON-LD check per Google's docs (#552)
- 0.55.0 (2026-12-08): assistant quiet times, silent during video calls and set hours (#243)
- 0.54.0 (2026-12-08): workspace groups everywhere, show a group with a click (#543); issue hooks (#544); Manage GitHub issues skill and `track_issue` MCP tool (#545)
- 0.53.0 (2026-12-08): agents' uploads through the page's file dialog, tab opener fix (#540)
- 0.52.0 (2026-12-07): wake a sleeping Mac for scheduled runs (#498), network shares and S3 buckets in files panes (#499), iPhone Siri and Shortcuts, speech recognition only while someone speaks (#243)
- 0.51.0 (2026-12-06): skill catalog (#527), workspace groups and reordering (#525), iPhone groups (#529)

## In progress / next


- JARVIS-style assistant (#243): phase 2 done in 0.64.0; tuning with a real microphone and a real video call, dictation with a real hotkey
- Wake helper (#498, done): first real wake on the owner's Mac (allow it in System Settings); launchd spawn constraint after that

## Waiting

- iPhone companion 0.52.0 (Siri and Shortcuts, groups) in App Store review (submitted 2026-12-07; 0.50.0 approved)

- Passkeys (WebAuthn) in Mac browser panes (#162): waiting for Apple to grant the browser passkey entitlement (requested 2026-11-08; still Submitted on 2026-12-09; asked Apple Developer Support the same day)
- Paid features: licence for the assistant (#244): on hold while cmds is an internal tool
