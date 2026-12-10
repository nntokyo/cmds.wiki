# Roadmap

Kept in step with the [issues](https://github.com/nntokyo/cmds/issues). Last updated: 2026-12-11.

## Next release (merged, not yet released)

- Preview pane videos pause when the pane is hidden (#568, PR #569)
- Video editing bar: trim every clip (#570, PR #571)
- Video contact sheets for agents (video_frames) and text always rendered (#572, PR #573)
- Video tools name the file macOS cannot read (#574, PR #575)
- Video subtitles: WebVTT (.vtt) as well as SubRip (#576, PR #577)
- Video frames at given times (--at / times) to check subtitle timing (#579, PR #580)
- Video renders say when texts or subtitle cues fall after the end (#581, PR #582)
- Video info and video frames read GIFs (#583, PR #584)
- Video editing: GIFs as clips (#586, PR #587)

## Under consideration

- Windows version in Rust; cmds moves to the Rust version later (#560). First version: terminal and agents, a coordinator view and job distribution across PCs, browser and previews. Not urgent (decided 2026-12-11): Mac work first, design in spare time

## Released recently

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


- JARVIS-style assistant (#243): tuning with a real microphone and a real video call
- Wake helper (#498, done): first real wake on the owner's Mac (allow it in System Settings); launchd spawn constraint after that

## Waiting

- iPhone companion 0.52.0 (Siri and Shortcuts, groups) in App Store review (submitted 2026-12-07; 0.50.0 approved)

- Passkeys (WebAuthn) in Mac browser panes (#162): waiting for Apple to grant the browser passkey entitlement (requested 2026-11-08; still Submitted on 2026-12-09; asked Apple Developer Support the same day)
- Paid features: licence for the assistant (#244): on hold while cmds is an internal tool
