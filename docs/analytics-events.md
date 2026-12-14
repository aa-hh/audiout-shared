# Analytics events

This is the shared list of every analytics event name the Mac app and the
iPhone app send, and what each one carries. Both apps read PostHog data by
event name, so a name in this file is a contract: renaming or re-shaping an
event here breaks any dashboard or funnel built on the old one. Add new
events here; do not rename an existing one without checking who is watching
it.

Values that reference a word like "measured" or "settled" use the words
defined in `CONTEXT.md` in this repository — that glossary is the single
place those words are defined; this file only says which property carries
which one.

Consent differs by app and is not symmetric. The phone is opt-out: analytics
are on from first launch, and the Settings "Share usage data" switch turns
them off. Off means the SDK is never started, so nothing at all is sent. A
phone that answered the retired one-time question keeps that answer. Debug
builds of the phone never start the SDK, so nothing a developer or a test run
does reports. Every phone event sent while
demo mode is active carries `demo: true`. The Mac is opt-out, but only through
the free trial: analytics are on from first launch, with a Settings switch to
turn them off that sticks once flipped. A paid user is asked once — a direct
buyer sees the onboarding usage-stats card, a trial converter sees a one-time
popover right after their paid key is accepted — and declining stops future
collection, though whatever the trial already sent stays. Rulings: owner,
2026-09-12 for the Mac, 2026-10-20 for the phone (on by default; the
2026-10-14 opt-in ruling is retired). A joined report that lines
up a Mac and a phone by `mac_id` only fails to find a match for a paid user
who declined that one-time ask, a Mac whose owner turned the Settings switch
off during the trial, a phone that connected before any Mac analytics fired,
or a phone whose owner turned "Share usage data" off.

`mac_id` is the join key between a Mac and the phones connected to it. It is
the value the Mac sends as `serverID` in its `welcome` message when a phone
connects (`AudioutProtocol`'s `CompanionMessage`); the phone reads it there
and attaches it to its own events. It is a random per-install identifier,
not tied to any Apple ID, name, or hardware serial.

No event, from either app, ever carries a device name, a person's name, an
email address, a bundle identifier, a network identifier, or any other
directly identifying value. Where an app or speaker matters to an event, the
property is a count, a category, or a bucketed number — never the name
itself.

| event | sent by | properties | allowed values | when it fires |
|---|---|---|---|---|
| `app:launched` | mac | — | — | The app launches. The one event that carries PostHog's own coarse geoip lookup on the request; no property of its own. |
| `takeover:retry_tapped` | mac | — | — | The main-mix "Speakers unreachable" strip's Try Again button is clicked. |
| `license:buy_link_opened` | mac | `source` | `note`, `license_sheet`, `settings`, `gate` | A Buy link is opened, from any of the four places it appears. `mixer_note` is the pre-2026-09-26 name of `note`. `license_sheet` stopped 2026-10-04 (build a10b776f): the Settings licence sheet lost its Buy button. |
| `license:removed` | mac | — | — | The user removes their license key from the license sheet. |
| `license:key_submitted` | mac | `outcome`, `source` (from the gate or a connected iPhone; absent from the settings sheet) | `outcome`: the verification result — exactly `active`, `revoked`, `unknown`, `invalid`, `unreachable`, `no_server`, `no_key`; `source`: `gate`, `phone` | A pasted or typed license key is submitted, from the settings sheet, the first-run gate, or a key sent by the connected iPhone. |
| `license:enter_sheet_opened` | mac | `source` | `settings`, `note` | The "Enter a license key" sheet opens, from its Settings button or the popover note's "I have a key". |
| `license:gate_shown` | mac | — | — | The first-run license gate window is shown. |
| `license:trial_started` | mac | — | — | The first-run gate's Start Trial button is clicked. |
| `license:banner_shown` | mac | `day` | `3`, `1` | The days-left-in-trial banner is shown, with how many days remain. |
| `license:expired_gate_shown` | mac | — | — | Retired 2026-09-26 (stream ends): an unregistered install now runs limited to one speaker instead of showing an expired gate. |
| `license:limit_hit` | mac | `attempted` | `speaker`, `group`, `sync` | An unregistered install tries something the one-speaker limit refuses: a second speaker, a group, or the sync wizard. |
| `license:switch_offer_used` | mac | — | — | The row's "Play here instead" offer, raised after a refused second speaker, is clicked. |
| `license:thank_you_shown` | mac | — | — | The popover's thank-you card is shown to a trial that converted, once per popover open. |
| `license:thank_you_closed` | mac | — | — | The thank-you card's Close button is clicked. |
| `license:conversion_consent_opted_in` | mac | — | — | A trial converter accepts the one-time post-purchase usage-statistics ask. Grant-only: there is no matching decline event, since a decline just stops future events. |
| `license:launch_clamp_lifted` | mac | `clamped`, `speaker_count` | `clamped`: `speakers`, `scene`; `speaker_count`: the number of speakers in what was stored, as a string | At launch an unregistered install replaced a stored two-or-more-speaker selection or scene with This Mac (spec J5), and the licence answer that same launch then lifted the one-speaker limit; the selection it dropped is not restored. Owner accepted this 2026-10-04 and wants it counted. |
| `survey shown` | mac | `$survey_name`, `$survey_id`, `$survey_iteration`, `$survey_iteration_start_date` | — | An in-app Mac survey's invite appears in the Mixer's note slot. Two kinds: the expired-trial survey (the trial has ended, the user has streamed on two separate days since, usage statistics are on, the PostHog survey is active, and the invite is not yet spent), and any PostHog survey of type `api` whose `appearance.widgetLabel` holds the app's settings as JSON text (`{"audiout": …}`), offered when the app's own rules, with that survey's values, say this install is owed it. Fires on each open the invite appears, up to 3 opens (Answer, Not now or a third close without either spends it). |
| `survey sent` | mac | `$survey_name`, `$survey_id`, `$survey_iteration`, `$survey_iteration_start_date`, `$survey_response_<question id>`, `$survey_questions` | `$survey_response_<question id>`: a string for a single-choice question and for the open question, an array of strings for a multiple-choice question, a rating answer as the number as a string (`"0"` to `"10"`, or `"1"` to `"5"`), and an email question's answer as the literal `"provided"`, or the property is absent. The email address itself is never sent to PostHog; it goes only to the licence server. | Send or Skip is clicked at the survey's text step. The open question's value is the one free-text property the Mac app sends. |
| `survey dismissed` | mac | `$survey_name`, `$survey_id`, `$survey_iteration`, `$survey_iteration_start_date`, `$survey_response_<question id>` for answers given so far, `$survey_questions`, `$survey_partially_completed` | as `survey sent` | Not now or Escape is pressed, the popover is hidden or the user switches tab while the survey card is up, or the popover closes a third time with the invite up and neither Answer nor Not now clicked. Answers given before quitting part-way ride on this event; there is no partial `survey sent`. |
| `license:key_pasted` | mac | `outcome` | `no_key`, `filled` | The Paste button on the license gate is clicked, with whether the clipboard held a usable key. |
| `license:resend_requested` | mac | — | — | The gate's "Resend" (license email) is requested. |
| `mixer:bt_pairing_settings_opened` | mac | — | — | "Pair a Bluetooth speaker" opens macOS's own Bluetooth settings pane. |
| `mixer:volume_adjusted` | mac | `control` | `device`, `master`, `app` | A volume slider (a speaker, Main Audio's master, or a per-app fader) is moved, once per control per mixer session. |
| `mixer:device_mute_toggled` | mac | `muted` | `true`, `false` | A speaker's mute button is toggled. |
| `mixer:device_selected` / `mixer:device_deselected` | mac | `kind`, `refusal_reason` (only when refused) | `kind`: the speaker's connection kind; `refusal_reason`: why the toggle was refused | A speaker is added to or removed from Main Audio (the fired name depends on the direction). |
| `mixer:membership_hint_dismissed` | mac | — | — | The first-run "tap a speaker to add it" hint is dismissed by the first real membership edit. |
| `mixer:reconnect_requested` | mac | — | — | A speaker row's reconnect control is clicked. |
| `speaker:visibility_changed` | mac | `visibility`, `count` | `visibility`: `whenAvailable`, `always`, `hideWhenNotInUse`; `count`: how many speakers the gesture changed, as a string (This Mac is never counted) | A speaker's "Show in Mixer" setting is changed and saved, from any door (a Mixer row's menu, the sidebar menu, a sidebar drag, or the speaker's own page). One event per gesture, after the save; not sent when nothing changed or the save failed. |
| `speaker:settings_opened` | mac | `door` | `mixer_menu`, `sidebar_menu`, `manage_speakers` | A speaker's settings page is opened: from a Mixer row's "Speaker settings…" menu item, the sidebar's "Speaker settings…" context item, or the Mixer's "Manage speakers…" action. The `overview` door never shipped in a release and is not a value. |
| `speaker:forgotten` | mac | `scenes` | the number of scenes the speaker was a member of, as a string | A remembered speaker the Mac cannot find is forgotten (removed from every scene and from the library). Once per speaker, after the save; a speaker with a live device is skipped and sends nothing. |
| `speaker:library_counted` | mac | `airplay`, `bluetooth`, `cast`, `mac`, `unknown`, `found`, `away`, `lost`, `total` | all counts, as strings. By kind: `airplay` (HomePod, Apple TV, AirPort Express, Sonos and other AirPlay speakers), `bluetooth`, `cast`, `mac` (This Mac), `unknown` (a remembered speaker whose kind the Mac does not know); by reach, excluding This Mac: `found` (seen and reachable), `away` (seen but unavailable), `lost` (not seen this launch); `total`: every speaker in the library | Once per launch, when the search for speakers settles: the list the Mac can see has not changed for half a second, or ten seconds have passed since the first speaker appeared. Not sent on a launch that never sees a speaker. The owner wants `unknown` to show how often real users have speakers of unknown kind. |
| `settings:pane_selected` | mac | `pane` | the clicked pane's title | A different Settings pane (General, Audio, and so on) is selected. |
| `settings:buffer_changed` | mac | `ms` | the new buffer size in milliseconds | The audio buffer size picker in Settings is changed. |
| `settings:excluded_app_removed` | mac | — | — | An app is removed from the per-app exclusion list in Settings. |
| `settings:excluded_app_added` | mac | — | — | An app is added to the per-app exclusion list in Settings. |
| `settings:reconnect_at_launch_toggled` | mac | `enabled` | `true`, `false` | The "reconnect speakers at launch" switch is toggled. |
| `settings:launch_at_login_toggled` | mac | `enabled` | `true`, `false` | The "launch at login" switch is toggled (fires on the attempted state, whether or not macOS honors it). |
| `settings:menu_bar_icon_changed` | mac | `style` | `audiout`, `speaker` | The "Menu bar icon" choice in Settings › General is changed. |
| `update:ready_prompt_shown` | mac | `reminder` | `true`, `false` | The "new version is ready" alert is shown: `false` when the background download finishes, `true` for each repeat while the update still waits to install. |
| `update:ready_prompt_answered` | mac | `choice`, `reminder` | `choice`: `restart`, `later`; `reminder`: `true`, `false` | The "new version is ready" alert is answered. `restart` installs the update and relaunches now; `later` leaves it to install when the app quits. |
| `speaker:privacy_settings_opened` | mac | `access` | `local_network` | The Speakers overview's "Local Network access is off" row's Open Privacy Settings… button opens macOS's Privacy & Security ▸ Local Network pane. |
| `surface:shown` | mac | `screen` | the screen shown (mixer, scenes, and so on) | The app's popover or window is shown after being hidden. |
| `surface:screen_selected` | mac | `screen` | `mixer`, `groups` (the Scenes screen; the value name is unchanged on purpose), `speakers`, `settings` | The user switches tabs/screens inside the app's surface. |
| `surface:pin_toggled` | mac | `pinned` | `true`, `false` | The popover's pin (keep open) control is toggled. |
| `connection:failed` | mac | `kind`, `cause`, `speaker`, `trigger` | `kind`: the speaker's connection kind; `cause`: the failure cause; `speaker`: a per-install number for the speaker (the same counter `bt_sync:link_settled` uses), never its id or name, absent from builds before 2026-11-01; `trigger`: `user` when a person selected, retried or reconnected that speaker, or moved Main Out onto it, from the Mac or the phone, in the last 30 seconds, else `auto` | A speaker the user wants (selected, a redirect target, or a member of the playing group) enters the failed state. |
| `connection:connected` | mac | `kind`, `speaker`, `trigger`, `recovered`, `recovery_seconds_bucket` | `kind`, `speaker`, `trigger`: as on `connection:failed`; `recovered`: `true` when this connect ends a run of `connection:failed` for the same speaker, else `false`; `recovery_seconds_bucket` (only when `recovered` is `true`): seconds from that run's first failure, as `0-9`, `10-59`, `60-299` or `300+` | A non-local speaker the user wants connects. A `connection:failed` with no recovered connect for the same `speaker` after it is a failure the user gave up on. |
| `connection:diagnosis_shown` | mac | `cause` | the failure cause | The connection-failure diagnosis panel is shown for a speaker. |
| `connection:retry_clicked` | mac | — | — | The diagnosis panel's Retry is clicked. |
| `airplay:code_prompt_shown` | mac | `kind` | `password`, `onScreenCode` | The sheet asking for a speaker's AirPlay password or on-screen code opens on the Mac. |
| `airplay:code_submitted` | mac | `kind`, `outcome`, `source` | `kind`: `password`, `onScreenCode`; `outcome`: `accepted`, `rejected`, `failed`; `source`: `mac`, `phone` | A submitted password or on-screen code's connection attempt ends: connected, refused as wrong, or failed for another reason. |
| `airplay:code_forgotten` | mac | `kind` | `password`, `onScreenCode` | The user removes a speaker's saved password or pairing key from the device page. |
| `streaming:daily_active` | mac | `speaker_count` | count of non-local connected speakers | Once per local calendar day, the first time audio reaches a speaker. |
| `scene:created` | mac | `source`; `member_count`, `already_existed` (only from the sheet and suggestions) | `source`: `sheet`, `mixer` or `suggested`; `member_count`: count of speakers in the new scene; `already_existed`: `true`/`false` | A scene is saved, either from the mixer's "Save as scene" (which sends only `source: mixer`), the dedicated creation sheet (which sends `source: sheet` plus `member_count` and `already_existed`), or a suggested scene clicked in the Scenes sidebar (which sends `source: suggested` plus `member_count` and `already_existed`). |
| `scene:suggestions_hidden` | mac | — | — | The person clicks "Hide" on the Scenes sidebar's suggested scenes. Sent once; the block stays hidden after that. |
| `scene:renamed` | mac | — | — | A scene is renamed and saved. |
| `scene:membership_changed` | mac | `added` | `true`, `false` | A speaker is checked or unchecked in a scene's membership editor. |
| `scene:deleted` | mac | — | — | A scene is deleted. |
| `app_routing:app_added` | mac | — | — | An app is added to per-app routing (given its own destination). |
| `app_routing:destination_selected` | mac | `destination` | the chosen destination (a speaker, group, or Main Audio) | A per-app route's destination is changed. |
| `app_routing:group_selected` | mac | `members`, `dropped` | `members`: scene member count; `dropped`: how many of those members this app's route does not currently reach | A per-app route is pointed at a scene. |
| `app_routing:app_removed` | mac | — | — | An app's per-app route is removed. |
| `eq:opened` | mac | `door` | `row_button`, `menu`, `main_out_menu` | The per-speaker or Main Audio equalizer editor is opened, from whichever control opened it. |
| `eq:adjusted` | mac | `target` | `main_out`, `device` | An equalizer change is committed, for Main Audio or for one speaker. |
| `eq:reset` | mac | `target` | `main_out`, `device` | An equalizer is reset to flat, for Main Audio or for one speaker. |
| `main_out:target_selected` | mac | `target` | the new Main Audio target (a speaker, a scene, or similar) | Main Audio's target is changed. |
| `main_out:mute_toggled` | mac | `muted` | `true`, `false` | Main Audio's master mute is toggled. |
| `bt_sync:trim_committed` / `cast_sync:offset_committed` | mac | — | — | A drag on a speaker's sync offset control is released and the value is committed (Bluetooth or Chromecast, depending on which name fires). |
| `cast_sync:offset_reset` | mac | — | — | A Chromecast speaker's sync offset is reset. |
| `bt_sync:note_hidden` | mac | — | — | The "this speaker plays a little behind" first-join note is dismissed without starting the wizard. |
| `bt_sync:wizard_started` | mac | `target`, `door` | `target`: `local` or `bluetooth`; `door`: which of the four entry points opened it | The by-ear alignment wizard starts for a speaker. |
| `bt_sync:wizard_finished` | mac | — | — | The by-ear alignment wizard is completed (a result is kept). |
| `bt_sync:wizard_abandoned` | mac | `target_lost` | `true`, `false` | The by-ear alignment wizard is closed without finishing; `target_lost` is true if the speaker disappeared mid-run. |
| `bt_sync:mic_permission_answered` | mac | `granted` | `true`, `false` | The alignment wizard asked for the microphone on Start and got its answer (the system prompt, or macOS's stored decision). Once per run; not sent when the wizard cannot listen at all (no probe, or both speakers make the same sound). |
| `bt_sync:listening_ended` | mac | `outcome`, `attempt`, `value_ms_bucket`, `probe_sound` | `outcome`: `measured` (a usable measurement became the proposal), `implausible` (a measurement landed but read as the speaker playing before the Mac; Try again listens once more), `failed` (no usable measurement; the by-ear questions follow); `attempt`: `1`, `2` — which listening pass of the run this was; `value_ms_bucket` (only on `measured` and `implausible`, omitted on `failed`): the measured value before clamping, as `below_-4`, `-4_to_0`, `0-9`, `10-39`, `40-99`, `100-199` or `200+`; `probe_sound`: `glide_chord`, which probe sound the Mac staged; builds before 2026-10-06 send no value | The wizard's listening screen ends, for any reason other than the wizard closing. |
| `bt_sync:mic_retried` | mac | — | — | "Try again" is pressed on a proposal the microphone measured, and the wizard listens again. Only the first rejection of a measured proposal re-listens; the second reads "Align by ear" and is not this event. |
| `bt_sync:drift_corrected` | mac | `action`, `placement`, `magnitude_ms_bucket`, `surfaced` | `action`: `correct`, `swap_recorrect`; `placement`: `gap`, `slew`; `magnitude_ms_bucket`: `0-9`, `10-39`, `40-99`, `100+`; `surfaced`: `true`, `false` | The passive drift tracker moves a Bluetooth speaker's alignment after measuring it from the playing music. Fired after the move lands, never before: a `gap` move lands at once, a `slew` when its last step (or its in-gap remainder) lands. A slew replaced by a newer correction before it lands is not counted. No device names or ids. |
| `bt_sync:drift_window_ended` | mac | `result`, `trigger`, `refusal`, `error_ms_bucket`, `speaker_count`, `has_reference` | `result`: `aligned` (no Bluetooth speaker matched a peak), `observations`, `merged`, `rebaselined`, `unusable`, `blind`; `trigger`: `periodic`, `clock_jump`, `reconnect`, `audio_mode_change`, `silence_to_audio`, `verify`, `retry`; `refusal` (only when `result` is `unusable`): `reference_too_quiet`, `reference_too_narrowband`, `reference_too_periodic`, `slices_too_short`, `no_convincing_peak`; `error_ms_bucket` (only when `result` is `observations`; the largest per-speaker absolute error in the window): `0-9`, `10-39`, `40-99`, `100+`; `speaker_count`: number of Bluetooth speakers in the window; `has_reference`: `true` when an AirPlay or Cast anchor was part of the window, else `false` | The passive drift tracker finishes analysing one microphone window, fired beside the local `drift_window_result` line. No device names, ids or raw milliseconds. |
| `bt_sync:drift_window_skipped` | mac | `reason` | `reason`: `window_in_flight`, `blind`, `no_baselines`, `no_mic_permission`, `mic_start_failed` (the window never started); `empty_capture`, `no_mic_timestamp`, `reference_not_aligned` (the window was recorded but thrown away before analysis); `clock_step_storm` (a speaker's clock stepped often enough to be marked a bad link, so its steps take no windows) | The passive drift tracker could not take, or had to discard, a sampling window. One event per skip or drop. |
| `bt_volume:hardware_toggled` | mac | `enabled` | `true`, `false` | The "Control speaker volume" checkbox on a Bluetooth speaker's detail page is flipped, and the new choice was saved to disk. Not sent when the save fails. |
| `onboarding:usage_stats_opted_in` | mac | — | — | The user turns on "Share anonymous usage statistics" during first-run setup, with the card's "Share Usage Counts" button. This is the event that makes every other opt-in Mac event start flowing; it can only ever be seen after the fact, from the presence of later events. |
| `onboarding:setup_completed` | mac | — | — | First-run setup is marked complete. |
| `onboarding:step_granted` | mac | `step` | `audio`, `local_network`, `bluetooth`, `speaker_sync`, `remote_control`, `audiout_remote`, `usage_stats` | A first-run setup step turns complete while the Setup window is open (a grant landing, or the iPhone connecting). Not sent for a step already complete when the window opened. Steps before the usage-statistics card are held in memory and sent only once the user opts in during that same session; a decline or quit drops them. |
| `onboarding:step_skipped` | mac | `step` | `bluetooth`, `remote_control`, `audiout_remote`, `usage_stats` | The user passes on a skippable setup step (Skip for now, or No Thanks on usage statistics). Same hold-until-opt-in rule as `onboarding:step_granted`, so a usage-statistics decline is never actually sent. |
| `onboarding:moved_to_applications` | mac | — | — | The user takes the "Move to Applications" alert shown when macOS is running Audiout from a temporary read-only location, and the copy in Applications is in place with the relaunch started. Not sent when any step of the move fails. Held until the usage-statistics opt-in like the other onboarding rows; sent by the copy in Applications on its first launch after the move. |
| `bt_sync:link_settled` | mac | `speaker`, `codec`, `jump_count`, `settle_seconds_bucket`, `offset_ms_bucket`, `offset_source`, `speaker_kind` | `speaker`: a per-install index (a plain counter, different for every copy of Audiout), never the Bluetooth UID, address or name; `codec`: the negotiated Bluetooth codec, absent if it cannot be read; `jump_count`: number of clock jumps since this connection; `settle_seconds_bucket`: seconds from connect to settled as `0-9`, `10-29`, `30-59` or `60+`, absent when the 60 s floor produced the verdict rather than ten jump-free seconds; `offset_ms_bucket`: see the phone table below; `offset_source`: see below; `speaker_kind`: `bluetooth` (this event only ever fires for Bluetooth speakers) | Once per Bluetooth connection, the first time the Mac's clock verdict reaches settled, or when the link drops before that happens. Opt-in only; never sent for a user who has not turned on "Share anonymous usage statistics". |
| `bt_sync:offset_applied` | mac | `offset_source`, `offset_ms_bucket` | `offset_source`: `measured`, `firstPass`, `fromLastTime`; `offset_ms_bucket`: see the phone table below | Each time the Mac applies an offset to a Bluetooth speaker, whether from a fresh measurement, a first-pass measurement, or the value remembered from the speaker's last connection. Opt-in only. |
| `remote_invite:sheet_shown` | mac | `state` | `allow_off`, `qr`, `connected` | Retired 2026-11-01 (stream ends): the alignment wizard's "Measure with your iPhone" panel was removed (Audiout PR #380), so the Mac no longer sends this. It used to report which of the panel's three visible states it opened in. |
| `remote_invite:settings_link_opened` | mac | — | — | The "Open audiout.app/remote" button under Settings' Allow switch is clicked. |
| `remote_invite:setup_card_shown` | mac | — | — | The first-run setup card for Audiout Remote is shown. |
| `remote_invite:setup_link_opened` | mac | — | — | The setup card's "Open audiout.app/remote" button is clicked. |
| `support:diagnostics_saved` | mac | — | — | The user saves a diagnostics file from Settings. |
| `intro:card_seen` | phone | `mac_id` (absent before a Mac connects) | — | The phone app's introductory card is shown on first launch. |
| `intro:find_mac_tapped` | phone | `mac_id` (absent before a Mac connects) | — | The intro card's "Find your Mac" control is tapped. |
| `connect:connected` | phone | `mac_id` | — | The phone successfully connects to a Mac. |
| `demo:entered` | phone | `mac_id` (absent — demo mode has no real Mac) | — | The phone enters demo mode (the pretend Mac with six pretend speakers). |
| `speaker:password_prompt_shown` | phone | `mac_id`, `kind` | `kind`: `password`, `onScreenCode` | The phone's sheet asking for a speaker's AirPlay password or on-screen code opens. |
| `sync:opened` | phone | `mac_id`, `speaker_kind`, `speaker_model` | `speaker_kind`: `bluetooth`, `airplay`, `cast`; `speaker_model`: the receiver's own product identity as the Mac read it, never anything the user typed — AirPlay the advertised TXT `model` code (`AudioAccessory5,1`), Cast the advertised `md` string (`Google Nest Mini`), Bluetooth either `bt:<vendor>:<product>` with four lowercase hex digits each (`bt:004c:2002`) or a phrase from a fixed product list matched against the speaker's name (`jblflip`); advertised strings are trimmed and capped at 40 characters; absent when the Mac read no identity, or from a Mac older than this field | The sync screen for one speaker is opened. |
| `sync:measure_tapped` | phone | `mac_id`, `speaker_kind`, `speaker_model`, `trigger` | `speaker_kind`, `speaker_model`: see above; `trigger`: `start`, `retry_after_refusal`, `still_off` | The Measure (tuning fork) button is tapped, starting a probe run. `trigger` says which door it came through: the first run of the sheet, Try again on a refused verdict, or Try again on a measured one the user says is still off. |
| `sync:verdict` | phone | `mac_id`, `speaker_kind`, `speaker_model`, `offset_source`, `settled`, `offset_ms_bucket`, `verdict`, `probe_sound`, `refusal_reason` | `speaker_kind`, `speaker_model`: see above; `offset_source`: `measured`, `firstPass`, `fromLastTime`, `byEar`; `settled`: `true`/`false`, the Mac's clock verdict for that speaker at this moment; `offset_ms_bucket`: `0-9`, `10-39`, `40-99`, `100+` (absolute value, in milliseconds); `verdict`: `applied`, `firstPass`, `refused`; `probe_sound`: `glide_chord`, which probe sound the Mac staged; builds before 2026-10-06 send no value; `refusal_reason`: `couldnt_hear_both`, `interrupted`, `microphone_unavailable`, `mac_refused`, `stopped` — present only when `verdict` is `refused`, and never the Mac's own refusal sentence | A probe run finishes and the phone shows its result. |
| `sync:run_cancelled` | phone | `mac_id`, `speaker_kind`, `speaker_model`, `how` | `speaker_kind`, `speaker_model`: see above; `how`: `cancel_button`, `sheet_closed` | A probe run in flight is stopped by the user before it reports — the run page's Cancel, or the sheet closing mid-run. Not sent for a run that already finished. |
| `sync:recheck_accepted` | phone | `mac_id`, `speaker_kind`, `speaker_model` | see above | The phone's offer to re-check a first-pass measurement (once the Mac reports the speaker settled) is accepted. |
| `sync:by_ear_nudged` | phone | `mac_id`, `speaker_kind`, `speaker_model` | see above | The user moves the by-ear slider one step in the sync sheet. One event per nudge, so a run's count says how much fiddling it took. Owner ruling 2026-09-10; the earlier reading (once per run that could not get a confident answer) is retired. |
| `consent:granted` | phone | `mac_id` | — | The Settings "Share usage data" switch turns sharing on. Grant-only: turning it off sends nothing. |
| `connect:failed` | phone | `reason` | `local_network_denied` (the Local Network permission appears denied), `not_approved`, `approval_timed_out`, `mac_too_old` (the Mac refused the phone's newer protocol), `mac_too_new` (the Mac speaks a newer protocol than the phone), `mac_busy` (server full), `mac_disabled` (control from iPhone turned off on the Mac), `identity_refused` (the Mac rejected this phone's key or its signature), `identity_mismatch` (the Mac's certificate is not the one it advertised), `pairing_closed` (this phone is new to the Mac and the Mac is not taking new ones), `mac_quit` (the Mac app shut down), `link_lost` (keepalive timeout), `dial_failed` (transport or handshake failure), `other` | A connection attempt ends without a session, or a live link drops. `dial_failed`, `link_lost`, `mac_quit`, `identity_mismatch`, `pairing_closed` and `other` fire once per unbroken run of attempts; the rest fire each time. Never in demo mode; never when the user hung up. |
| `remote:command_sent` | phone | `mac_id`, `command` | `command`: `setDeviceSelected`, `retryConnection`, `setMainOut`, `setDeviceVolume`, `setDeviceMuted`, `setSpeakerVisibility`, `forgetSpeakers`, `setMainOutMasterVolume`, `setMainOutMuted`, `createGroup`, `updateGroup`, `deleteGroup`, `setGroupMuted`, `addAppRoute`, `removeAppRoute`, `setAppDestination`, `setAppVolume`, `setConnectVolume`, `setStartBufferMs` | A user gesture sends a command to a live, real Mac. Sliders count once per gesture (the final send), never per tick. Alignment, password, icon and licence commands are not counted. Not sent in demo mode. |
| `license:purchase_started` | phone | — | — | Buy is tapped with a loaded product; the App Store sheet is about to appear. |
| `license:purchase_ended` | phone | `outcome` | `success` (verified; `license:claim_ended` follows), `cancelled`, `pending` (Ask to Buy / SCA), `unverified`, `failed` | The App Store purchase call returns. |
| `license:claim_ended` | phone | `outcome`, `claim_source` | `outcome`: `claimed`, `refunded`, `rejected`, `not_confirmed`; `claim_source`: `purchase`, `restore`, `launch`, `update` | The licence server answers for a verified transaction, or the phone stops asking after its retries. `claim_source` rather than `source`, which already carries `phone` on every phone event. |
| `license:restore_ended` | phone | `outcome` | `found` (an entitlement was handed to the claim), `nothing_to_restore`, `unreachable` | "Restore purchase" finishes its App Store sync. |
| `license:product_unavailable` | phone | — | — | A product load attempt ends with no product (App Store unreachable or product missing). |
| `support:report_shared` | phone | `mac_id` | — | A "Report a problem" file is generated for the share sheet. |
| `survey sent` | phone | `$survey_id`, `$survey_response_f448feab-cc6c-4d7c-a170-25bdfe732045`, `$survey_questions`, `app_version`, `app_build`, `device_model`, `os_version` | `$survey_id`: `01a150ee-31ea-0000-d6de-9435bddba5f6` (the "iOS beta feedback" survey, type api); the response property: the tester's free text; `device_model`: the hardware id (`iPhone16,1`); `$geoip_disable`: `true` and `$process_person_profile`: `false` always | A TestFlight or Debug build's feedback sheet sends, only when the tester taps Send. PostHog's own survey event name, not this file's `area:action` form, so it lands in the survey's results. Posted straight to the capture endpoint, not through the SDK: it goes out whatever the "Share usage data" answer, in Debug too, with a fresh random `distinct_id` each time, and carries no `mac_id`, `source` or `demo`. |

## Licence server events

The licence server (`aa-hh/audiout-license-server`) also sends events, always
gated `sent by: server` below. Its distinct id is the Mac's `install_id` —
the same value that is the Mac's own PostHog anonymous id — except for
`build_downloaded`, which has no install to name and uses a random throwaway
id instead, and a `license_purchased` bought with no prior trial, which is
named by the Paddle transaction id instead of an install.

| event | sent by | properties | allowed values | when it fires |
|---|---|---|---|---|
| `trial_started` | server | `outcome`, `offline_start` | `outcome`: `issued`; `offline_start`: `true`/`false`, whether the trial's start date predates this request (the Mac started it offline, days earlier) | A new trial key is issued. |
| `trial_resumed` | server | — | — | A device asks for a trial it already has, and gets the same key back. |
| `trial_refused` | server | `state` | `live`, `expired`, `converted` | A device asks for a trial and is refused because it already has one in that state. |
| `trial_expired` | server | `converted` | `false` | The daily cron marks a trial expired without it having converted. |
| `trial_converted` | server | `days_into_trial`, `after_expiry` | `days_into_trial`: whole days from trial start to purchase; `after_expiry`: `true`/`false`, whether the trial had already expired at purchase | A trial key's purchase webhook lands and the trial is marked converted. |
| `license_purchased` | server | `from_trial`, `source` | `from_trial`: `true`/`false`; `source`: where the purchase came from, including `apple` for an App Store purchase | A purchase webhook issues a paid key, once per sale. |
| `build_downloaded` | server | `major` | the downloaded build's major version | A build is downloaded. |

## Diagnostic logs

Alongside events, the licence server and the website send PostHog Logs
(OpenTelemetry log records, EU cloud, 14-day retention). Same project, same
rules as events: no device name, person's name, email, bundle identifier or
network identifier. The Mac app sends no logs: its diagnostic log is written
on the Mac and stays there. The phone sends none either: it writes an
`os.Logger` log on the phone, under the categories `connection`, `session`,
`licence` and `analytics`. A line carries no person's or Mac's name, no
speaker name, no app name or bundle identifier, no licence key and no token.
It does carry the anonymous ids the events carry — `mac_id`, and the phone's
own PostHog anonymous id in the report's header — and the request id of a
command, because a line is written for every event captured and for every
command refused or timed out. That log never leaves the device by itself.
"Report a problem" in the phone's Settings attaches this launch's lines to an
email the user reads and sends.

| `service.name` | sender | gate | what a line is |
|---|---|---|---|
| `license-server` | licence server worker | always on; no PII by construction | one `log.*` call from `src/log.ts`: a fixed message, attributes carry ids and outcomes. Emails and IPs appear only as `to_hash` / `ip_hash` (salted SHA-256, first 8 bytes). Never a key or token. |
| `website` | website worker | always on | errors only: `path`, `method`, `error`. |

Resource attributes on every record: `service.name` and
`deployment.environment` (`production`, `staging`, `development`). Filter the
Logs view by `service.name` first.

### Failure reports from the Mac app

Instead of logs, the Mac app sends the failures a user felt to PostHog error
tracking, as `$exception` events. Same gate as every Mac event: the "Share
anonymous usage statistics" opt-in, off by default. The exception type is one
of the names below, each written into the Mac's source as a literal, so no
runtime value can become an exception's identity. Only the properties listed
here leave the Mac; the speaker id, the file path and the raw error text stay
in the local log. That type is the only locator a report carries; the matching
line in the Mac's local `telemetry.jsonl`, at `level:error`, holds the detail.
Unhandled crashes are reported by the PostHog SDK itself and are not in this
list. The phone's unhandled crashes are reported the same way, by the SDK
itself under the same consent answer, and the phone defines no exception types
of its own.

A report with a `cause` property also sets `$exception_fingerprint` to
`<type>:<cause>` and `$issue_name` to `<type> (<cause>)`, so PostHog files each
cause as its own issue. Builds before 2026-11-01 group every cause of a type
into one issue.

| exception type | properties | allowed values | when it fires |
|---|---|---|---|
| `airplay:session_failed` | `state`, `cause`, `wasStreaming`, `speaker` | `state`: `failed`, `passwordRequired`; `cause`: `authRequired`, `codeRequired`, `codeEveryTimeUnsupported`, `homeMembersOnly`, `droppedMidStream`, `unknown`; `wasStreaming`: `true`, `false`; `speaker`: as on `connection:failed` | A live AirPlay session dies while the user still wants that speaker on. |
| `airplay:connect_failed` | `cause`, `reason`, `speaker` | `cause`: `timingUnavailable`, `authRequired`, `codeRequired`, `codeEveryTimeUnsupported`, `homeMembersOnly`, `timedOut`, `unknown`; `reason`: the sender error's case name (`engineNotRunning`, `initFailed`, `operationRejected`, `sessionFailed`, `passwordRequired`, `unknownOutput`, `invalidDescriptor`, `engineThreadFailed`, `opTimedOut`), the timing gate's outcome when `cause` is `timingUnavailable` (`needsApproval`, `timingPortsUnavailable`), or else the Swift error's type name; `speaker`: as on `connection:failed` | An AirPlay speaker fails to connect. `reason` says why when `cause` is `unknown`; the error text stays local, because it can name the speaker. |
| `airplay:password_store_failed` | `operation` | `save`, `delete` | The Keychain refused to save or delete a speaker's AirPlay password; the speaker id and OSStatus stay local. |
| `capture:whole_system_failed` | `kind`, `retrying` | `kind`: `tap_creation_failed`, `aggregate_device_failed`, `format_read_failed`, `device_lost`, `os_unsupported`; `retrying`: `true`, `false` | System audio capture fails while capture is wanted. |
| `local_playback:start_failed` | `site` | `synced_local`, `app_routes`, `capture_state`, `leveled` | Playing through the Mac's own speakers fails to start (a "play everywhere" selection or a "This Mac"-routed app), so the Mac stays silent while the speakers play. The error text stays local. |
| `sync:restart_failed` | — | — | The local playback engine fails to restart after the Mac's output device changed or the machine woke, so the Mac stays silent until the next change. The error text stays local. |
| `settings:save_failed` | `domain`, `code` | `domain`: the Cocoa error domain; `code`: the Cocoa error code | A settings file cannot be written. The error's localised description stays local, because it can carry a file path. |
| `settings:file_corrupt` | `files` | a comma-joined list of Audiout's own settings file names, never a user path | Unreadable settings files are set aside at launch. |
| `bt:connect_failed` | `reason` | `timeout`, `no_audio_endpoint`, or a Bluetooth status code as `0x` hex | A Bluetooth speaker fails to connect. |
| `bt_sink:dead` | `reason` | `device_gone`, `device_gone_at_start`, `render_stalled` | A Bluetooth speaker's sink found its device gone or its render callback stalled and tore itself down. |
| `bt_volume:hardware_write_failed` | — | — | Setting a Bluetooth speaker's own volume fails, so that speaker's slider goes back to scaling the sound on the Mac for the rest of the session. The speaker id stays local. |
| `companion:identity_load_failed` | — | — | The Mac cannot load or create the TLS identity the iPhone link needs, so the companion server stays stopped and "Pair an iPhone" does nothing. The error and OSStatus stay local. |
| `bt_volume:store_write_failed` | — | — | The "Control speaker volume" choices cannot be saved to disk. The choice still holds for the session. The error text stays local, because it can carry a file path. |

## Notes on shared properties

- `offset_source` (`measured`, `firstPass`, `fromLastTime`, and, on the phone
  only, `byEar`): where the applied offset came from. Corresponds to
  `CONTEXT.md`'s "Offset source", "First pass," and "Timing from last time."
  Published by the Mac on `DeviceState.AlignmentState.source`; the phone
  reads it rather than computing it, except for `byEar`, which only the Mac's
  own by-ear wizard can produce.
- `settled` (`true`/`false`): the Mac's clock verdict for a Bluetooth
  speaker at the moment of the event. Corresponds to `CONTEXT.md`'s
  "Settled." The wire's own words are `settling`/`steady`; this property is
  the boolean form of that same verdict.
- `speaker_kind` (`bluetooth`, `airplay`, `cast`): which kind of speaker the
  event is about.
- `offset_ms_bucket` (`0-9`, `10-39`, `40-99`, `100+`): the applied offset's
  size in milliseconds, in absolute value, bucketed so no event carries a
  raw, potentially fingerprinting number.
- `verdict` (`applied`, `firstPass`, `refused`): what the phone did with a
  measurement it just took.
- `mac_id`: the join key described above.
- `demo` (phone only, `true`): present on every phone event sent while demo
  mode — the pretend Mac with six pretend speakers — is active; absent
  otherwise. Filter it out of any insight meant to count real use.
- `distribution` (`official`, `source`), Mac only, on every event: whether
  the copy is a release the owner signed with the Audiout Developer ID team
  or a copy someone built from the public repository. The token that reaches
  PostHog is committed in that repository, so source builds report like
  shipped ones; the Mac decides the value from its own code signature, never
  from anything in the build. A source build has no licence server and so
  never appears in a purchase funnel — filter every insight by this property
  so the two populations do not blend.
- `survey shown`, `survey sent` and `survey dismissed`, and their
  `$`-prefixed properties, are PostHog's own survey contract, not this
  file's `category:object_action` scheme.
