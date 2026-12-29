# Changelog

All notable changes to TrueMinutes releases.

## [Unreleased]

## [0.9.16] — 2026-12-28

### Home layout fix · Build 202612290003

- Home now fits the window again. On smaller windows and laptop screens, the top and bottom of the app could be cut off, including parts of the sidebar.

### Responsiveness and sidebar · Build 202612290002

- Fixed a freeze that could occur while syncing deleted meetings with cloud settings open.
- The Home header and recording controls now stay in place as you scroll.
- The expanded sidebar spaces navigation buttons evenly and shows the Settings label when selected. Narrow sidebars keep the compact gear.

### Google Drive hotfix · Build 202612290001

- Editing a meeting or updating meeting memory now uploads changes without scanning the entire Google Drive library afterward.
- After one initial check, TrueMinutes asks Drive for changes since the last successful check. Manual sync, automatic checks and deletion review remain available.

### Hotpatch · Build 202612280002

- When 25 or more deletion records arrive from another Mac, review the list before they take effect here. Choose **Apply deletions** to continue or **Review later** to keep sync paused. Reopen the list in **Settings → Integrations → Sync across Macs**. If the list changes before you confirm, TrueMinutes asks again.
- Open **Changelog** under **Settings → General → Help and updates** to see release notes on the TrueMinutes website.
- TrueMinutes now verifies the update feed and release notes, and checks the signed download before unpacking it.
- Speech downloads now check file contents against the app’s trusted list. Connections to model hosts, cloud services and integrations have tighter restrictions on redirects.

### Meetings

- Meetings with a complete transcript and summary no longer say “No transcript”. Existing ones are corrected the next time TrueMinutes opens. A meeting that stopped processing but still has transcript text now says **Incomplete**.
- Select several meetings and move, archive or delete them together. Click a date to select that whole day, tick single meetings, Shift-click for a range, or drag the selection onto a folder. Moving a selection never moves other meetings in the same series.
- Going back from a meeting returns you to the same place in the list, with your search, filters and selection intact.
- The list has a new look: each day is a card, summaries show two lines, and headings stay in view as you scroll.

### Appearance

- The ribbon and gradients from the TrueMinutes website now sit behind the app and follow your theme in light and dark. They are quieter on reading pages, and off when macOS is set to reduce transparency or increase contrast.

### Fixed

- Updating TrueMinutes no longer erases saved sign-ins and API keys. macOS can block a new version from reading them until you choose **Authorize access**, and the app used to treat that as having none saved. If accounts were signed out after an earlier update, sign in to them once more.
- Google Drive sync renews a rejected sign-in by itself. If that isn’t enough, Settings shows **Sign in again** instead of asking you to connect an account that is already connected. A full Drive, a busy service or a blocked account now has its own message.
- Automatic sync keeps trying when the first sync after opening the app fails. It used to stop until you chose **Sync now**.

## [0.9.15] — 2026-12-26

### A calmer Settings

- Every Settings page now has the same layout: short titled groups, one line of explanation at most, and the control on the right. Longer explanations are behind an info button.
- Pages adapt to the window. Small windows stack controls and show the sidebar as icons; large windows use two columns.
- Search finds single settings, opens the right page and outlines the result.
- All themes are visible at once, and permissions show their state with one clear button.
- **Remind me about calendar meetings** moved from Privacy to Capture.
- Opening Settings no longer saves your API keys to the Keychain again. They are saved only when you change them.
- Windows that open over the app shrink to fit it and can be resized.
- Speech and translation model downloads show their progress. They used to say “Connecting…” until the download finished. They can also be cancelled.
- The 12.5 GB translator for less common languages is no longer listed for everyone. A meeting that needs it offers the download and names the language, and **Add a language** in Settings checks any language in advance.
- A meeting no longer has to wait for a translator: choose **Continue without it** to finish the transcript and summary now. If fewer than 1 in 10 lines need the extra translator, the meeting finishes without asking.

### Meetings find their project

- TrueMinutes compares meetings that have no project with the projects you already have. It adds a meeting on its own only when the discussion is similar and names the project several times.
- When a meeting is similar but the project isn't clearly named, you get a suggestion. Open **Unassigned → Review suggestions** to add several at once, or choose **Not a match** to stop that suggestion.
- Meetings added to a project also connect with its other meetings in Memory.

### People, words and projects

- Recognizing people across meetings works far more often. Turn it on in **Settings → Transcription → Voices**, name a speaker, and choose **Remember this voice**. TrueMinutes suggests the name next time and you confirm it. Voices are encrypted, stay on this Mac, and can be forgotten one by one or all at once.
- Final transcripts now listen for each project's own words: names, corrections and terms from its other meetings.
- **Settings → Transcription → Check past corrections** replays your past fixes and shows how many this version gets right, and whether that improved since the last one.
- Open **Project brief** on any project to see current decisions, what changed and why, and what is still open. Every item opens its source, and nothing is marked changed or done until you confirm it.
- Ask finds more of the relevant discussion when an answer is spread over several people's turns.

### Simpler Memory settings

- Turn Memory on and it works. **Build from**, **Extraction pipeline** and the model size limit are now plain choices under **More Memory options**. Your earlier choices are kept.
- Memory keeps adding meetings when your Mac is low on memory. Only the AI step waits.
- Memory tells you when it is working without AI and offers a small on-device model (Qwen 3.5 4B, 2.74 GB). Your model for summaries and Ask doesn't change.
- One incomplete AI reply no longer stops a meeting from being added to Memory.

## [0.9.14] — 2026-12-23

### Find the right recording

- Group meetings by date, project or series. Collapse a group to focus on the next one, or click a project name to open it.
- Use **With transcript** to find recordings you can read. **Needs attention** shows recording, transcription and summary errors.
- A matching calendar event or meeting room can supply the saved transcript name. Recurring meetings show the date and time separately in the library. Reconnecting a calendar also checks older recordings.
- For unnamed calls, review a suggested title from the calendar or transcript and choose **Use as title**. Your edits take priority.
- Google Meet, Microsoft Teams, Zoom, Slack, Webex and Discord now have built-in logos. Renaming a meeting keeps its logo. Click the icon in the transcript header to correct it on this Mac. Choose **Automatic** to undo the correction.

### Organize a series once

- Browse **Projects** to find related series and one-off discussions. The sidebar groups matching project names across calendar accounts and nests subprojects. **Other meetings** shows calls outside a series.
- Assign or drag a recurring meeting to a project or series to include past and future calls. Turn off **Apply to the whole series** in **Organize meeting** to move just one recording.
- Find ungrouped recordings in **Unassigned**. If a recurring invite is missing, open **Organize meeting → Series** on an unnamed call to review similar times. Rejoining one invitation no longer creates a recurring series by itself.

### Ask and Memory

- With Memory enabled, Trace History checks the same series first and then the same project. Meetings assigned to different projects stay separate even when they share a recurring invite.
- See matching transcript excerpts while Ask prepares an answer. Open a source to check a quote, search for an exact phrase in quotation marks or ask what changed since an earlier discussion.
- **Future meetings only** excludes existing sources. Resuming with that setting keeps previously processed sources and skips material added while Memory was off.

### Recording and performance

- Switching browser tabs during a call no longer ends the recording or prompts you to record it again. The live transcript shows a single notice when another tab is playing audio.
- The local inference helper can go idle after it finishes work.

### Before updating

- This update upgrades the local meeting library. Back up your library before updating if you may need to return to an older version.
- Signed with TrueMinutes Internal and distributed without Apple notarization. macOS may show a Gatekeeper warning or ask for Keychain access after the update.

## [0.9.13] — 2026-12-21

### Find recurring meetings

- Open **Series** in the sidebar to see recurring discussions together. Use **Projects** to find related series and one-off meetings.
- Check **Needs review** when TrueMinutes can’t place a meeting confidently. You can assign a series or project, exclude a suggestion or reset those choices. Your manual folders stay in place.
- With Memory enabled, Trace History looks for related events in the same series first, then in a shared project. A common topic or speaker alone no longer connects separate meetings.

### Ask TrueMinutes

- See matching transcript excerpts while Ask prepares an answer. Open a source to jump to the original passage. These previews stay out of saved chat history.
- Ask what changed since an earlier discussion. Ask checks the linked sources against your selected meetings and flags conflicting accounts for review.
- Ask about a clear owner, deadline or decision in one selected meeting to get a direct quote when the transcript supports a single answer. Ask checks for later corrections before saving it.
- Search for spoken phrases in quotation marks without turning words inside them into date filters or requests for a different answer format.

### Memory settings

- Selecting **Future meetings only** excludes existing sources from Memory. Turning Memory back on with the same setting keeps previously processed sources and skips material added while it was off.

### Installation

- This build uses the TrueMinutes Internal signing identity and has no Apple notarization. macOS may show a Gatekeeper warning or ask for Keychain access after updating.

## [0.9.12] — 2026-12-20

### TrueMinutes Memory

- Turn on **TrueMinutes Memory (Context Graph)** in Settings → Integrations. Choose existing and future meetings or start with future meetings only. You can include recordings, imported transcripts and personal notes separately.
- Open **Trace History** from a decision, action item, question or note. Follow the discussion across meetings and jump to the original transcript, import or personal note.
- Ask what changed, why a decision was made or which commitments are still open. Choose a project or meetings to narrow the answers. Check the linked sources when a result matters.
- Review possible reversals, dependencies and completions before they change the history. Your reviews survive a rebuild.
- Open a briefing from the calendar before a meeting. Home shows follow-ups and connections that need review.

### Processing and sync

- Memory is off by default. It processes saved transcripts on this Mac and yields to recording, transcription and Ask. It uses lightweight extraction when no compact model is available. You can pause, resume, rebuild or delete the graph in Settings.
- If encrypted sync is enabled, events, supporting quotes, connections and reviews sync across devices. Deleting graph data also syncs those deletions. Large deletions can pause sync for review. Your meetings and transcripts are preserved.

### Installation

- This build uses the TrueMinutes Internal signing identity and has no Apple notarization. macOS may show a Gatekeeper warning or ask for Keychain access after updating.

## [0.9.11] — 2026-12-16

### Lower CPU usage

- Fixed a loop that could cause TrueMinutes and the macOS authentication service (coreauthd) to use excessive CPU while checking saved credentials.
- TrueMinutes now waits five seconds before retrying a missing or unavailable credential during routine settings checks. Saving a credential or granting access refreshes the result immediately.

## [0.9.10] — 2026-12-16

### Transcripts and speakers

- Save a corrected spelling to your Personal Dictionary and reuse it in future transcripts. Review, disable or remove saved spellings in Settings.
- Edit a speaker for one line or a whole group, and review the affected lines before merging. Experimental local voice profiles can suggest names when enabled. Save a profile only with permission.
- Protect transcript edits when background processing finishes.

### Home and Ask

- Expand Home lists to see more work. Open a suggested question as an editable draft scoped to the meeting.
- Read conversation history, meeting titles and timestamps more easily in light mode. Recording and transcription indicators stay visible as they animate.
- Start locally without an account and set up sync later.

### Installation

- This build uses the TrueMinutes Internal signing identity and is not Apple-notarized. macOS may show a Gatekeeper warning or request Keychain authorization.

## [0.9.09] — 2026-12-02

### Recording and transcription

- **Simpler transcription settings.** Choose how you want TrueMinutes to transcribe, then open advanced settings for model and engine controls.
- **Menu bar recording.** Start an in-person recording directly from the menu bar. An upcoming calendar meeting appears up to 15 minutes before it starts. Choose **Record** to prepare to capture when you join, or **Skip** to dismiss that meeting.
- **Multi-display recording status.** Drag the floating recording pill to another display while recording.
- **Clearer speaker turns.** For new recordings with timed post-meeting transcription, TrueMinutes can split text as speakers change and flag overlapping speech. Voices mixed into the same track during overlap can still be difficult to attribute.
- **Speaker echo preview.** An optional setting under **Transcription → Advanced settings** reduces detected speaker playback in live mic transcription while preserving the original audio. It’s off by default.
- **Subtitle comparison.** When you import an SRT or VTT into a newly recorded meeting, the preview can show likely matches alongside the recorded text. Both sources keep their original timestamps and text.

### Ask and meeting library

- **Better cross-meeting answers.** Ask searches across more relevant meetings and transcript passages for topics discussed over time, with links back to the source.
- **Correct meeting status.** Meetings now move out of the processing state when their summaries are ready. Older meetings stuck in that state can recover when their saved transcript and summary are already complete.

## [0.9.08] — 2026-11-28

### Fixed
- Reopens meeting libraries created by earlier development builds. The update recognizes their existing database migrations and preserves saved meetings, transcripts, folders, and Ask conversations.

## [0.9.07] — 2026-11-28

### Added
- First-time setup offers Parakeet v3 on Apple Silicon. It improves English transcripts after recording and uses your vocabulary to help recognize names.
- Track the model download from setup or Settings. If you quit during download, TrueMinutes checks and reuses completed files when you reopen it.

### Changed
- Removed unused interface and audio-storage code.

## [0.9.06] — 2026-11-27

### Fixed
- Follow the microphone state shown in Google Meet picture-in-picture.
- Recover browser audio capture after stream interruptions and cancel stale restart attempts when capture stops.

### Added
- An optional project workspace groups meeting evidence and linked tasks.

### Changed
- Updated the meeting library, Ask message formatting, calendar, and settings layouts.

## [0.9.05] — 2026-11-17

### Added
- **External transcripts** can be imported from TXT, Markdown, SRT, VTT, DOCX, selectable-text PDF, or pasted text. Review a preview and parser warnings before importing.
- **Meeting mapping** adds an imported transcript to an existing meeting or creates a library meeting with your chosen title and date. Multiple sources retain their speaker labels and cue/page/paragraph locations.
- **Source management** opens retained original files and removes individual imports while preserving recorded transcripts. Ask source links reveal the relevant transcript row.

### Fixed
- **Evidence safety** keeps imported subtitle times separate from recorded audio, preserves imports during audio recovery, and prevents imported corrections from being attached to unrelated audio.
- **Summary review** preserves edited summaries and offers a separate generated draft; outdated drafts cannot replace notes after transcript changes.
- **Cloud sync** includes imported text and provenance without uploading local source paths or original document files. Immediate import/removal changes receive distinct revisions.

### Notes
- Scanned PDFs need selectable text; OCR is not included. Imports are limited to 20 MiB per file.
- This update retains the existing internal signing channel and is not Apple notarized.

## [0.9.04] — 2026-11-16

### Fixed
- **OneDrive connection** uses the identity already returned by Microsoft sign-in, avoiding an unnecessary profile request that could falsely report denied app-folder access.
- **Switching cloud accounts** joins each provider's existing vault and preserves the previous account's key. Pending changes and conflicts must be resolved before switching.
- **Vault recovery** restores verified keys without automatically clearing cloud files. Failed switches restore the previous provider and key.
- **Library compatibility** preserves existing libraries when updating from recent development builds.

### Added
- **Meeting memory** adds a rebuildable local search catalogue, hybrid retrieval, structured project context, recorded commitments, and source-backed decisions across meetings.
- **Portable embeddings** adds an isolated embedding XPC service and support for a verified locally installed EmbeddingGemma model, with Apple embedding fallback when unavailable or incomplete. Model weights are not bundled.
- **Answer review** adds bounded evidence review, optional separately installed independent review models on supported hardware, and exact transcript quotations when stronger wording cannot be verified.

### Improved
- **Grounding** validates final citations against current transcript rows, preserves tentative wording, constrains project scope before topic ranking, and avoids claiming that an uncompleted recorded commitment is currently open.
- **Conversations** reliably reset and cancel requests; late results cannot overwrite a new conversation. Saved chats refresh without polling.
- **Ask controls** use a compact scope/mode toolbar and grouped exports. Auto and Think deeper use different evidence and time budgets with the same selected model and source checks.
- **Library count** shows all visible recordings and separately describes saved-transcript coverage.
- **Home** moves Record in person to a prominent header action and adapts stats to the available width. Sidebar backgrounds remain continuous in windowed and fullscreen layouts.
- **Idle UI** avoids publishing unchanged diagnostic text and removes a repeating Ask icon pulse.

### Qualification and limitations
- OneDrive/Google Drive switching in both directions, encrypted catch-up, key recovery, and a full app restart were verified on one Mac. All original meeting and transcript IDs were retained. Second-Mac recovery and expired-token refresh remain separate qualification gates.
- Real-corpus retrieval and native conversation, cancellation, citation navigation, scope, mode, and layout checks were exercised. Summarizer-generated references are provisional silver references, not human-reviewed factual accuracy labels.
- Retrieval completeness, reliable live task status, useful verified synthesis, and a real future-recording-to-answer qualification remain open. Experimental model-extracted events were not promoted into production memory.
- Think deeper expands evidence and time budgets; it does not guarantee a better answer or select a different reasoning model.
- This update retains the existing internal signing channel and is not Apple notarized. Saved credentials may require Keychain authorization again.

## [0.9.03] — 2026-10-29

### Added
- **OneDrive sync** offers encrypted meeting-library sync through your OneDrive app folder, alongside Google Drive. One provider runs at a time, with pending-change checks before switching and recovery-key verification when connecting another Mac.
- **Account setup** offers Google, Microsoft, or a local-only start. Calendar setup separately lets you choose the same account, a different account, or skip calendar access.

### Improved
- **Product design** adds shared glass surfaces, refreshed typography, original TrueMinutes branding, and responsive setup layouts with side-by-side model cards on wide windows.
- **Speech setup** removes the unused Apple realtime language installer and settings. The active live transcription workflow continues to use WhisperKit; existing translation routes and model revisions are retained.
- **Recording reliability** keeps capture alive when you focus a VDI/remote desktop (Citrix, Horizon, Windows App) during Slack, Teams, Meet, Zoom, or Webex — idle/post-call leave still ends the session.

### Notes
- Sync does not upload audio recordings. Microsoft organization policies may restrict OneDrive consent or app-folder availability.
- Automated regression tests passed; this release does not claim a new real-audio transcription accuracy qualification or second-Mac recovery qualification.
- This update uses the existing internal signing channel and is not Apple notarized. macOS may ask you to authorize saved credentials again.

## [0.9.02] — 2026-10-27

### Improved
- **Meeting organization** groups recordings using their titles and transcript content, then keeps new meetings with the matching category.
- **Recording status** makes microphone and meeting-audio activity visible in the expanded status pill, with live source levels and transcript updates.
- **Meeting controls** use a more consistent layout across meeting detail and list views, with smoother recording and meeting prompts.
- **Capture reliability** retains microphone capture through transient Slack accessibility gaps and improves meeting evidence selection across browser windows.
- **Live transcription** follows newly recognized speech and improves speaker and audio-source activity feedback.

### Notes
- Source-level stop-path investigation identified synchronous main-actor finalization work as a likely cause of brief UI stalls; an M4 Pro hang report is still needed to confirm the exact blocker on that device.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.9.01] — 2026-10-25

### Improved
- **Transcript recovery** checks saved audio against transcript coverage and targets uncovered trailing audio, reducing unnecessary full-recording retries after a short capture gap.
- **Speaker separation** assigns generic speaker labels using the saved microphone and meeting-audio tracks, with manual speaker correction when a label needs fixing.
- **Transcript corrections** can be tied to matching source-track audio and retained locally; opt-in vocabulary learning supplies hints to later transcription.
- **Recording reliability** preserves captured audio when live captions are unavailable and continues with post-recording transcription.
- **Speech settings** add configurable final processing models and clearer transcript recovery controls.

### Notes
- Automatic speaker labels can be uncertain when speakers overlap or transcript rows contain multiple voices; users can correct the label.
- Audio-backed transcript and speaker corrections are retained locally as feedback records. Stored audio examples are not yet used to train model weights.
- Browser capture still requires explicit confirmation for that meeting and may include other tabs from the same browser.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.9.0] — 2026-10-20

### Highlights
- **Live English captions** for paid-product meetings: native streaming speech recognition with realtime English display, typewriter turns, and cleaner punctuation/paragraphs.
- **Appearance themes**: Slack-inspired BrandAccent palettes in Settings, with a clearer General layout.
- **Recording pill waveform**: editable color, height, and vertical orientation with live preview.
- **Meet / Edge PWA reliability**: active-call detection for Chromium Meet PWAs, FloatingPill mic sync restored, and auto-quit on real hang-up without breaking transcription.

### New — Live speech & captions
- Native speech router and route manifest for streaming ASR engines (Apple streaming, Whisper, sidecars, and managed challenger routes).
- **EnglishCaptionController** path for high-quality English realtime captions; source language remains locked except for language ID.
- Live transcript typewriter rows, soft-join of micro-finals, and punctuation applied once per turn (avoids one-word “Take./A./T.” fragments).
- Phrase memory from right-click transcript edits so corrections stick across the session.
- Language identification (ECAPA), speech evidence history UI, and ASR engine / native speech settings cards.
- Indic translation and script-recovery stack (IndicTrans2, script recovery, Translate-Gemma, Apple local translator) behind Transcriber contracts.
- Local ASR install/model store, session metrics/diagnostics, vocabulary and correction stores.
- SpeechProbe QA target and extensive replay/soak/benchmark tests plus ASR eval scripts.

### New — Appearance & pill
- **BrandAccent** theme system (Slack-like horizontal swatches) wired through AppTheme / DesignTokens.
- Floating pill waveform settings: color, bar height, vertical vs horizontal axis, synced preview.
- Meeting detail and live transcript chrome updates for the new caption rows (island/pill morph policy unchanged aside from authorized waveform/settings work).

### Improved — Meeting detection & mic
- Edge / Chromium Google Meet PWA: activation usability re-arm; title-based join when Accessibility controls are barren; CGWindow titles such as `Google Meet` with speaker glyph treated as active call.
- Chromium join inference hold narrowed to **unknown + empty controls** (barren-only), so prejoin flaps no longer latch mute or block leave/auto-quit.
- **MicCapturePolicyEvaluator**: `barrenTitleKeepsMic`, `allowCaptureWhenMuteUnreadable`, and `allowExplicitIncludeWhileOwnedRecording` restore FloatingPill mute sync with Meet while an owned recording is active.
- RecordingSession mic context uses process liveness checks for the mic policy.

### Fixed
- Fragmented live turns from punctuating every micro-final; cleanup now soft-joins and punctuates at live turn boundaries.
- FloatingPill unmute stuck after Meet prejoin → joined transitions.
- Auto-quit / mic sync regressions introduced while fixing PWA detection — leave and hang-up behavior restored without weakening live transcription.
- CI Sparkle workflow keeps skipping `add-trusted-cert` when the TrueMinutes Internal identity is already valid.

### Notes
- Browser capture still requires explicit confirmation for that meeting and may include other tabs from the same browser.
- Meeting leave detection, Teams screen-share retention, and recording cutoff policy are intentionally unchanged except for the barren-hold / mic-sync restores above.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.8.9] — 2026-10-09

### Improved
- Browser meetings retain recording through tab switches and hidden controls while the meeting host remains running without hang-up evidence.
- Installed meeting web apps receive better background Accessibility detection.
- Live Whisper transcription retains more quiet and accented speech, with longer default chunks and improved decode recovery.
- Native titlebar and traffic lights stay visible, with green-button fullscreen toggling and Escape to exit fullscreen.
- Meeting prompts and the recording pill follow fullscreen meeting Spaces and display the meeting app icon.
- The recording waveform moves more smoothly and stays inside the compact pill.
- Meeting audio capture prefers a built-in device clock when listening through USB, Bluetooth, or external outputs, and discovers browser/Electron audio helpers.

### Fixed
- Transient system-audio startup failures receive bounded retries; failed starts can be retried from the menu panel.
- Recording hold uses sustained meeting-input inactivity as additional hang-up evidence, while retaining browser mute and Accessibility-blackout safeguards.
- Green-button click interception is limited to the actual button and preserves modified clicks.

### Notes
- Browser capture still requires explicit confirmation for that meeting and may include other tabs from the same browser.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.8.8] — 2026-10-05

### Improved
- **Join island** is a 280×55 capsule with violet Transcribe, then a countdown chip, a one-line news-ticker headline, and a 5px full-width bottom bar that moves green → amber → red as the timer runs out. The teardrop drop / bounce intro is unchanged.
- **Live prompts** keep a smooth 15s countdown; the timer chip turns amber at 10s and red at 5s. **Calendar prompts** show no timer and dismiss manually or one minute after the scheduled start.
- **Recording pill** keeps the deployed compact→expanded morph; Mic uses a slash/color mute affordance with a fixed “Mic” label.
- **Keychain credentials** load from one Data Protection vault item after the first migrate, so launch should present at most one Always Allow instead of a prompt per saved key.

### Fixed
- **Speaker-off meeting capture** uses a Core Audio process tap for native Teams/Zoom and, after the usual per-meeting confirm, for browser Meet/Teams/Zoom, so remote audio is still recorded when Mac speakers are muted or off.
- **Menu bar panel** sizes to its actions instead of collapsing to a header-only strip, so Open, export, recent meetings, Settings, and Quit stay usable.
- **Teams Accessibility scan** no longer crashes the app when a meeting UI node is released while TrueMinutes is reading controls.
- **Internal signing pin** follows the active TrueMinutes Internal leaf so local and CI builds verify against the same certificate.

### Notes
- Browser capture still requires explicit confirmation for that meeting and may include other tabs from the same browser.
- Meeting leave detection, screen-share retention, and recording cutoff behavior are unchanged.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.8.7] — 2026-10-05

### Improved
- **Join island** drops from the camera as a water drop and settles into a compact 240×40 pill, with the dismiss control on the rim.
- **Calendar pre-join** uses the same island size and motion, with a starting-soon countdown that does not hide the later live-join island.
- **Recording pill** grows from a center hole into the vertical compact pill (including a standard mic control) and the smaller Mic/Stop card, then collapses back into that hole when capture ends.
- **Overlay policy** keeps the island and recording pill visible over fullscreen meeting Spaces without collapsing the recording chrome.

### Notes
- Meeting leave detection, screen-share retention, and recording cutoff behavior are unchanged.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.8.6] — 2026-10-05

### New
- **Calendar day, week, and month views** with account colors, event details, upcoming countdowns, and Join controls.
- **Home shortcuts** for open action items, recent meetings with processing status, and chats with message previews.
- **Optional Google Calendar connection during setup**, with connection status and a Skip for now action.
- **Custom database row notes** accessible from the Notes workspace.

### Improved
- **Meeting review** has responsive action buttons and audio controls, clearer transcript bubbles, summary previews, and source labels.
- **Library search** covers titles, notes, and transcripts, supports Command-F, and preserves archive and folder scope as results refresh.
- **Notes pages and databases** adapt to narrow windows, filter immediately, restore results when filters clear, and show loading and saving errors.
- **Summary editing** preserves unsaved drafts and reports save failures without closing the editor.
- **Home and sidebar navigation** retain the original scrolling sidebar and remove layout crossfades; chat dates and singular counts are corrected.
- **Privacy and setup** use consistent cards, clearer Google connection states, and isolated keyboard focus.
- **Floating meeting prompts** receive first-click and keyboard input and expose compact Transcribe and dismiss controls.
- **Menu panel** shows all meeting opportunities and distinguishes verified calls from calendar events awaiting a verified join.

### Fixed
- **Recording-start confirmation recovery** shows browser-audio consent in the main window and menu, uses the current pending session for confirmation, and clearly labels the pending decision instead of appearing stuck in detection.
- **Meeting overlay consistency** applies shared fullscreen/Space window configuration to the meeting prompt, browser confirmation, recording pill, and menu panel.
- **Native title-bar layout** leaves scene geometry under SwiftUI ownership to avoid conflicting AppKit layout overrides.
- **Menu dropdown over fullscreen apps** uses a nonactivating panel that opens in the foreground Space without activating the main window.
- **Release notes formatting** renders headings, bold text, and lists in the update window; GitHub releases include the full feature changelog.
- **Final audio transcription** improves recovery of trailing audio and transcript coverage during offline re-transcription.
- **Saved Google credentials** handle Keychain access failures explicitly and preserve usable connection state.
- **Workspace navigation and empty states** refresh selected views, expose row actions, and report failures clearly.

### Notes
- Meeting leave detection, screen-share retention, and recording cutoff behavior are unchanged.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.8.5] — 2026-10-04

### Improved
- Ask TrueMinutes composes on-device explanations and compares discussed options using cited meeting evidence, with facts separated from interpretation and recommendations.
- Follow-up questions retain meeting scope and date context; reasoning questions include more of the surrounding discussion so later alternatives are less likely to be missed.
- Answers and native tables, task lists, and charts receive citation validation and a separate evidence review before appearing in chat.
- Ask requests can be stopped, with more reliable cancellation and clearer generation errors.

### Fixed
- Fixed a local-model capability check that prevented Ask generation and displayed transcript excerpts instead of a composed answer. Failed generation now reports an error rather than saving a misleading fallback answer.
- Question phrases such as “and what options” no longer become unintended person filters.
- Extractive “Qwen not run” notes are excluded from answer evidence.
- A completed inference request no longer disconnects a healthy helper when its old timeout fires.
- Startup Keychain migration checks existing items without decrypting credentials or presenting authentication prompts.

### Notes
- Ask processing remains local. Evidence review improves grounding but does not guarantee correctness; larger meeting contexts can still take over a minute to answer.
- This update uses the existing internal signing channel and is not Apple notarized.

## [0.8.4] — 2026-10-04

### Fixed
- Google Calendar and Drive sign-in use a secure OAuth service; the Google client secret is no longer bundled in the app.
- Google token refresh preserves saved sessions and protects sign-out and account changes from late refresh results.
- Existing Google connections need one reconnect to migrate to the new sign-in service. Local meetings and encrypted vault data are preserved.

### Changed
- Google connections offer separate sign-out and revoke-access actions.
- Release packages are checked for bundled credentials before publishing.

## [0.8.3] — 2026-10-03

### New
- Encrypted Google Drive sync for meetings, transcripts, summaries, Ask chats, folders, and automation rules across Macs using the same Google account. Audio files stay on this Mac.

### Fixed
- Google Calendar and Drive connections retain their tokens across app relaunch; Keychain saves are verified before reporting a successful connection.
- Older remote snapshots and deletes cannot overwrite newer synced content.
- Drive sync completes the full listing, including libraries spanning more than twenty pages.
- Historical content is uploaded on first connection; interrupted uploads resume from the durable outbox.
- Sync progress and remote changes refresh in the app. Unexpected bulk remote deletes pause for review.

---

## [0.8.2] — 2026-10-02

### New
- **Ask TrueMinutes is now conversational** — Ask follow-up questions about a meeting transcript, summary, decisions, and action items from the meeting detail view.
- **First-time setup is now focused and guided** — New users start with a short setup flow for local AI models and permissions instead of the old product tour.
- **Recommended local models can download in the background** — You can continue setup and use TrueMinutes while transcription and summary models are prepared.
- **Permissions are easier to review** — Microphone, system audio, Accessibility, Calendar, and browser integrations now appear as compact cards with clear status and next steps.

### Improved
- **Meeting answers use better local context** — Ask TrueMinutes retrieves transcript and summary snippets more carefully before generating an answer.
- **Fewer surprise permission prompts** — TrueMinutes now asks for access from setup, Settings, or a feature action instead of prompting automatically on ordinary launch.
- **More reliable recording during screen sharing** — Meet, Teams, Zoom, Webex, and Slack calls are less likely to stop just because a share picker or temporary call window appears.
- **Clearer meeting cleanup** — Recent recordings and meeting details recover more gracefully when transcript, summary, or stop processing finishes after the main capture ends.

### Fixed
- **Ask answers parse more reliably** — JSON decoding and query parsing are more tolerant of model output variation.
- **Finished re-transcriptions no longer leave stale text on screen** — Meeting detail now refreshes after a successful re-transcription instead of continuing to show older polished paragraphs.

---

## [0.8.1] — 2026-09-27

This update focuses on making meeting recording stop and microphone-follow behavior more reliable across Google Meet, Microsoft Teams, and Slack Calls.

### Fixed
- **Google Meet recordings stop after you leave** — TrueMinutes no longer keeps recording just because the browser still has residual audio activity after a Meet call ends.
- **Google Meet microphone follow is safer** — the local microphone now stays off when mute state is missing, stale, ambiguous, or no longer tied to an active call.
- **Microsoft Teams screen share stability** — recording is retained through brief Accessibility blackouts during Teams screen sharing, VDI sessions, tab/window switches, and extended-display transitions.
- **Slack Calls mute sync** — Slack mute/unmute state is detected across sibling call windows so local microphone capture follows the actual call controls more accurately.
- **Release/update reliability** — Sparkle update publishing now builds, signs, uploads the DMG, and updates the public appcast from CI.

### Notes
- This build is internally signed, not Apple notarized. If macOS blocks first launch, use the install instructions included in the DMG.

---

## [0.9.8] — 2026-09-01

Compared to **0.9.7**:

### Fixed
- **DMG could not open libraries upgraded by a newer Xcode build** — Register `v16_ask_chat` and `v17_embedded_local_ai` schema versions so Ollama releases recognize databases created on the embedded-AI branch (tables are additive; summarization still uses Ollama).
- **Recording stops during Teams screen share on an extended display** — When screen sharing moves UI to a second monitor, Accessibility can go completely blank or emit empty `.left` titles while Teams is still running. Recording now holds through that blackout for up to 45 seconds (aligned with the AX missing-surface grace) and ignores blank-title leave signals during capture.
- **Ollama summarization retained** — This release is built from `main` (local Ollama stack), not the embedded LlamaRuntime branch.

---

## [0.9.1] — 2026-08-18

Compared to **0.9.0** (final usable app release):

### Fixed
- **Recording stops when switching to TrueMinutes during a call** — Extended the Teams/browser “unknown audio” grace period from 5s to 15s so foregrounding TrueMinutes no longer ends an active meeting recording.
- **Accessibility surface detection** — Validates native window presence and refines Microsoft Teams retention logic so joined meetings are not dropped when the scanner temporarily loses visibility.
- **Calendar crash on recurring events** — Prevents `Duplicate values for key` fatal errors when multiple occurrences of the same Google Calendar series are fetched.
- **Build size** — Links only the WhisperKit library product (excludes the WhisperKit CLI from the app bundle).

### Install note (unsigned / no Apple Developer account)
This build is signed with a local **TrueMinutes Internal** certificate, not notarized by Apple. See the `INSTALL — bypass macOS blocker.txt` file inside the DMG for step-by-step instructions.

---

## [0.9.0] — 2026-08-16

Initial internal release: meeting detection, local capture, WhisperKit transcription, Ollama summarization, menu-bar UI, and offline recovery pipeline.
