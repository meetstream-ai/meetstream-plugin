# MeetStream API endpoints: Bots

> Part of [`endpoints.md`](endpoints.md), split so each file stays under 20 KB.

## Bots

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `POST /api/v1/bots/create_bot` | Send a bot to a Zoom, Google Meet or Microsoft Teams meeting, now or at join_at. | body: **meeting_link** + 28 optional; responses: 200, 400, 401, 403, 404, 409, 422, 429, 500, 503, 507 | Create Bot |
| `PATCH /api/v1/calendar/scheduled_bots/{bot_id}` | Change the join time of a bot that is already scheduled, instead of deleting it and creating a replacement. | body: **scheduled_join_time**; responses: 200 | Reschedule Bot |
| `DELETE /api/v1/calendar/scheduled_bots/{bot_id}` | Take a bot with a future join time off the schedule, so it is never sent to the meeting. | responses: 200 | Delete Scheduled Bot |
| `GET /api/v1/bots/{bot_id}/status` | Check where a meeting bot is in its lifecycle, from joining and in-meeting through recording to stopped, without waiting for the next webhook. | responses: 200 | Get Bot Status |
| `GET /api/v1/bots/{bot_id}` | Fetch a bot's record: configuration, status, status timeline and artifact availability. | responses: 200, 403, 404 | Get Bot |
| `GET /api/v1/bots/{bot_id}/detail` | Participants activity can be fetched from the link in the response payload. | responses: 200, 403, 404 | Get Bot Details |
| `GET /api/v1/bots/{bot_id}/get_audio` | Get a download URL for the mixed meeting audio the bot recorded, the single blended track containing every participant in the call. | responses: 200 | Get Bot Audio |
| `GET /api/v1/bots/{bot_id}/get_video` | Get a download URL for the full meeting video the bot recorded on Zoom, Google Meet or Microsoft Teams. | responses: 200 | Get Bot Video |
| `GET /api/v1/bots/{bot_id}/get_recording_streams` | List the per-participant video recordings from a meeting, one stream per participant, each with its own download URL. | responses: 200 | Get Recording Streams |
| `GET /api/v1/bots/{bot_id}/get_audio_streams` | List the per-participant audio recordings from a meeting, one track per participant, with the availability status of each. | responses: 200 | Get Audio Streams |
| `GET /api/v1/bots/{bot_id}/remove_bot` | Ask a bot to leave its meeting. | responses: 200, 404 | Remove Bot |
| `POST /api/v1/bots/{bot_id}/remove_bot` | POST form of Remove Bot. | responses: 200, 404 | Remove Bot (POST) |
| `GET /api/v1/bots/{bot_id}/stop_status` | Check the progress of a stop request without stopping the bot again: requested, acknowledged, stopped, force-stopped or failed. | responses: 200, 404 | Get Stop Status |
| `POST /api/v1/bots/{bot_id}/pause_recording` | Sends a pause command to a bot in a Google Meet, Zoom or Microsoft Teams call and returns `200` once the bot accepts it. | responses: 200, 403, 404, 409, 429, 503 | Pause Bot Recording |
| `POST /api/v1/bots/{bot_id}/resume_recording` | Sends a resume command to a paused bot in a Google Meet, Zoom or Microsoft Teams call. | responses: 200, 403, 404, 409, 429, 503 | Resume Bot Recording |
| `GET /api/v1/bots/{bot_id}/get_speaker_timeline` | Get an ordered timeline of who spoke and when, with start and end times and the text of each speaking turn, for diarization and analytics. | query: format; responses: 200, 400, 403, 404, 409 | Get Speaker Timeline |
| `GET /api/v1/bots/{bot_id}/get_chats` | Read the in-meeting chat the bot captured, with the sender, timestamp and text of every message posted during the call. | responses: 200 | Get Bot Chats |
| `GET /api/v1/bots/{bot_id}/screenshots` | List the screenshots captured for a bot, newest first, with a one-hour download URL for each. | query: action, continuation_token, limit, meta, recorded_at_after, recorded_at_before; responses: 200, 403, 404 | Get Bot Screenshots |
| `GET /api/v1/bots/{bot_id}/screenshots/{id}` | Fetch one screenshot by id, with a fresh one-hour download URL. | responses: 200, 400, 403, 404 | Get Screenshot |
| `GET /api/v1/bots/{bot_id}/get_participants` | List everyone who was in the meeting, with join and leave times, so you can attribute speech and build attendance records. | responses: 200 | Fetch Participants |
| `DELETE /api/v1/bots/{bot_id}/delete` | Permanently delete a bot's stored recordings, transcripts and other media. | responses: 200 | Delete Data |
| `GET /api/v1/bots` | Page through the bots on your account with a cursor, up to 50 per page. | query: cursor, custom_attr[...], from, limit, platform, status, to; responses: 200 | List Bots |
| `POST /api/v1/bots/{bot_id}/send_message` | Post a chat message into a live meeting as the bot, so your agent can answer a question, share a link or confirm an action in the call. | body: **message** + 1 optional; responses: 200, 400, 403, 404, 409, 429, 503 | Send Message |
| `POST /api/v1/bots/{bot_id}/send_image` | Send an image into a live meeting as the bot's video feed, with a display duration. | body: img_url, img, display_duration, metadata; responses: 200, 400, 403, 404, 409, 429 | Send Image |
| `POST /api/v1/bots/{bot_id}/send_command` | Send a command to a bot that is in a live meeting. | body: **command**; responses: 200, 400, 403, 404, 409, 429, 501, 502, 503 | Send Command |
| `POST /api/v1/bots/{bot_id}/web_view` | Start a web page on a bot that is in a meeting, or replace the page on that slot (`camera`, `screen` or `none`). | body: **url** + 5 optional; responses: 200, 400, 404, 409, 429, 501, 502, 503 | Start Web View |
| `DELETE /api/v1/bots/{bot_id}/web_view` | Stop web view pages. | body: camera, screen, audio; responses: 200, 400, 404, 409, 503 | Stop Web View |

## Transcription

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `GET /api/v1/transcript/{transcript_id}/get_transcript` | Fetch a finished transcript by id, speaker labelled, with optional raw word-level timings for alignment, search and highlighting. | query: raw; responses: 200, 403, 404, 409, 422, 500 | Get Transcription |
| `POST /api/v1/bots/{bot_id}/transcribe` | Run transcription on a bot's recording using Deepgram, AssemblyAI, Sarvam, Interfaze (formerly JigsawStack), Smallest AI, Gladia, Soniox, Rev.ai, Speechmatics, AirCaps, ElevenLabs Scribe, xAI Grok or the MeetStream engi… | body: **provider** + 1 optional; responses: 200 | Transcribe |
| `GET /api/v1/bots/{bot_id}/transcriptions` | List every transcription job for a bot, with the provider used and its status, so you can pick up the finished transcript. | responses: 200 | Transcriptions |
| `GET /api/v1/bots/{bot_id}/get_transcript` | Fetch the first transcript created for a bot by its bot ID, without looking up the transcript ID first. | query: raw; responses: 200, 403, 404, 409, 422, 500 | Get Transcript by Bot ID |

## Calendar

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `POST /api/v1/calendar/create_calendar` | Connect a Google Calendar so MeetStream can read its events and send bots to the meetings on it automatically. | body: **google_client_id**, **google_client_secret**, **google_refresh_token** + 1 optional; responses: 200 | Create Calendar |
| `DELETE /api/v1/calendar/disconnect` | Disconnect a calendar account. | body: provider, account_id, purge_events; query: account_id, provider, purge_events; responses: 200, 400, 404, 409 | Disconnect Calendar |
| `GET /api/v1/calendar/calendars` | List the calendars on every connected Google and Outlook account, so you can show them in your own settings screen. | query: account_id, provider; responses: 200, 400, 404 | Get Calendars |
| `GET /api/v1/calendar/connections` | List the Google and Outlook accounts connected for calendar sync, with the status of each. | query: cursor, limit; responses: 200, 400 | List Calendar Connections |
| `GET /api/v1/calendar/connections/{provider}/{account_id}` | Get one connected calendar account by provider and email address. | responses: 200, 400, 404 | Get Calendar Connection |
| `DELETE /api/v1/calendar/connections/{provider}/{account_id}` | Disconnect one calendar account, and by default delete its synced events and the bots scheduled from them. | query: purge_events; responses: 200, 400, 404 | Delete Calendar Connection |
| `POST /api/v1/calendar/schedule/{event_id}` | Attach a bot to one synced calendar event. | responses: 200 | Schedule Event |
| `DELETE /api/v1/calendar/schedule/{event_id}` | Cancel the bot scheduled for a single calendar event, leaving the rest of that calendar's auto-scheduling untouched. | responses: 200 | Remove Schedule Event |
| `GET /api/v1/calendar/events` | Fetch the synced events for a connected calendar, including each meeting link and whether a bot is already scheduled for it. | responses: 200 | Fetch/Sync Events |
| `POST /api/v1/calendar/auto-schedule/enable` | Turn on automatic scheduling so a bot joins every eligible meeting on a connected calendar without a call per event. | body: default_bot_config; responses: 200 | Setup Cron |
| `POST /api/v1/calendar/auto-schedule/disable` | Turn off automatic scheduling for a connected calendar. | responses: 200 | Disable Cron |
| `GET /api/v1/calendar/auto-schedule/settings` | Returns whether calendar auto-scheduling is enabled and the default bot config used for automatically scheduled bots. | responses: 200 | Get Auto-Schedule Settings |
| `GET /api/v1/calendar/scheduled_bots` | Lists every bot that is still waiting to join a meeting: bots created with a future join time and bots that calendar sync scheduled. | query: limit; responses: 200 | List Scheduled Bots |
| `POST /api/v1/calendar/create_outlook_calendar` | Connect an Outlook / Microsoft 365 calendar using an Azure app registration's refresh-token flow. | body: **microsoft_client_id**, **microsoft_client_secret**, **microsoft_refresh_token** + 1 optional; responses: 200 | Create Outlook Calendar |

## Google signed-in bots

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `POST /api/v1/google-login-domains` | Register the dedicated Google Workspace domain that holds your bot accounts. | body: **sso_workspace_domain** + 2 optional; responses: 200 | Create Google Domain |
| `GET /api/v1/google-login-domains` | List the Google Workspace domains you registered for Google bot accounts, with the status of each. | responses: 200 | List Google Domains |
| `GET /api/v1/google-login-domains/{domain}` | Get the saved settings for one registered Google Workspace domain, with the bot accounts on it. | responses: 200 | Get Google Domain |
| `PATCH /api/v1/google-login-domains/{domain}` | Change a registered Google Workspace domain, for example its credentials or status. | responses: 200 | Update Google Domain |
| `DELETE /api/v1/google-login-domains/{domain}` | Unregister a Google Workspace domain. | responses: 200 | Delete Google Domain |
| `POST /api/v1/google-logins` | A Google bot account is a user in a Google Workspace that you set aside for MeetStream bots. | body: **domain**, **email**, **sso_private_key_pem**, **sso_cert_pem** + 1 optional; responses: 200 | Create Google Login |
| `GET /api/v1/google-logins` | List your Google bot accounts, optionally for one domain, with whether each one is active. | query: domain; responses: 200 | List Google Logins |
| `GET /api/v1/google-logins/{login_id}` | Get one Google bot account. | query: domain; responses: 200, 400, 403, 404 | Get Google Login |
| `PATCH /api/v1/google-logins/{login_id}` | Change a Google bot account, for example to rotate its SSO key pair or take it out of use. | body: **domain** + 3 optional; responses: 200 | Update Google Login |
| `DELETE /api/v1/google-logins/{login_id}` | Remove a Google bot account. | query: domain; responses: 200 | Delete Google Login |

## Teams signed-in bots

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `POST /api/v1/teams-login-domains` | Register the Microsoft 365 domain your Teams bot accounts sign in with. | body: **domain** + 2 optional; responses: 201, 400 | Create Teams Domain |
| `GET /api/v1/teams-login-domains` | List the Microsoft 365 domains registered for Teams bot accounts, with how many accounts each has and how many are active. | responses: 200 | List Teams Domains |
| `GET /api/v1/teams-login-domains/{domain}` | Get one registered Teams login domain, including each of its bot accounts and whether it is currently in use. | responses: 200, 404 | Get Teams Domain |
| `PATCH /api/v1/teams-login-domains/{domain}` | Rename a registered Teams login domain or change its login mode. | body: name, login_mode; responses: 200, 404 | Update Teams Domain |
| `DELETE /api/v1/teams-login-domains/{domain}` | Remove a Teams login domain and every bot account registered under it. | responses: 200, 404 | Delete Teams Domain |
| `POST /api/v1/teams-logins` | Register a Microsoft 365 account that Teams bots sign in as. | body: **domain**, **email**, **password** + 1 optional; responses: 201, 400 | Create Teams Login |
| `GET /api/v1/teams-logins` | List the bot accounts registered under a Teams login domain, with whether each is active and currently in use. | query: domain; responses: 200, 400, 404 | List Teams Logins |
| `GET /api/v1/teams-logins/{login_id}` | Get one registered Teams bot account, including its lease status and the result of its last sign-in. | responses: 200, 404 | Get Teams Login |
| `PATCH /api/v1/teams-logins/{login_id}` | Rotate a Teams bot account's password or turn the account on or off. | body: password, is_active; responses: 200, 404 | Update Teams Login |
| `DELETE /api/v1/teams-logins/{login_id}` | Delete a registered Teams bot account. | responses: 200, 404 | Delete Teams Login |

## MIA voice agents

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `POST /api/v1/mia` | For more information on customizing the payload, please refer to [MIA Configurations](https://docs.meetstream.ai/guides/mia/mia-custom-configurations) in our guides. | body: **agent_name**, **mode**, **model** + 6 optional; responses: 201, 400 | Create Agent Config |
| `PUT /api/v1/mia` | Update an in-meeting voice agent's configuration: its model, voice, transcriber, prompt, tools and interruption handling. | body: **agent_config_id** + 7 optional; responses: 200 | Update Agent Config |
| `GET /api/v1/mia` | List the voice agent configurations in your workspace, with the model, voice, transcriber and tool settings of each. | responses: 200 | Get Agent Configs |
| `DELETE /api/v1/mia` | Delete a voice agent configuration by id. | query: agent_config_id; responses: 200 | Delete Agent Config |
| `POST /api/v1/bots/{bot_id}/update_mia` | Update a running MIA voice agent mid-call: its prompt variables, system prompt or wake words. | body: agent_config_params, system_prompt, wake_word_enabled, wake_words, wait_for_ack; responses: 200, 400, 403, 404, 409, 429, 503 | Update Live Agent |

## Billing

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `GET /api/v1/billing/balance` | Available for all accounts. | responses: 200, 403, 404, 500 | Get Balance |

## zoomRtms

| Method and path | What it does | Request | Docs |
|---|---|---|---|
| `POST /api/v1/zoom_rtms` | Start Zoom RTMS Session | body: **zoom_rtms** + 12 optional; responses: 201, 400, 401, 403, 409, 422, 503 | Start Zoom RTMS Session |
| `GET /api/v1/zoom_rtms/{bot_id}` | Get Zoom RTMS Session | responses: 200, 401, 404 | Get Zoom RTMS Session |
| `POST /api/v1/zoom_rtms/{bot_id}/leave` | End Zoom RTMS Session | responses: 200, 401, 404 | End Zoom RTMS Session |
