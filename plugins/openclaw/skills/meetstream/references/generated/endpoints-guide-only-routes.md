# MeetStream API endpoints: Guide-only routes

> Part of [`endpoints.md`](endpoints.md), split so each file stays under 20 KB.

## Guide-only routes

Public routes that are in the guides but not in the API spec.

| Method and path | What it does | Docs |
|---|---|---|
| `POST /api/v1/zoom/oauth/apps` | Register a Zoom OAuth app (client ID, client secret, webhook secret); returns a zoa_ id. Secrets are not returned later. | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `GET /api/v1/zoom/oauth/apps` | List registered Zoom OAuth apps. | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `GET /api/v1/zoom/oauth/apps/{app_id}` | Get one Zoom OAuth app. | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `DELETE /api/v1/zoom/oauth/apps/{app_id}` | Delete a Zoom OAuth app (delete its credentials first). | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `PATCH /api/v1/zoom/oauth/apps/{app_id}` | Update a Zoom OAuth app, for example its rtms block for the Zoom RTMS connection. | https://docs.meetstream.ai/guides/app-integrations/zoom-rtms-connection |
| `GET /api/v1/zoom/oauth/authorize-url` | Build the Zoom authorization URL (zoom_oauth_app_id, redirect_uri). | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `POST /api/v1/zoom/oauth/credentials` | Create a Zoom credential from an authorization_code (MeetStream-managed) or an access_token_callback_url (customer-managed); returns a zoc_ id. Also served as /zoom/oauth/connections. | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `GET /api/v1/zoom/oauth/credentials` | List Zoom credentials for an app (zoom_oauth_app_id). | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `DELETE /api/v1/zoom/oauth/credentials/{credential_id}` | Revoke a Zoom credential at Zoom and delete its meeting mappings. | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `POST /api/v1/zoom/oauth/credentials/{credential_id}/sync-meetings` | Map the user's PMI and upcoming scheduled meetings to this credential. | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `GET /api/v1/zoom/meetings-to-credentials` | List meeting-to-credential mappings (meeting_id, credential_id, oauth_app_id, is_pmi). | https://docs.meetstream.ai/guides/app-integrations/zoom-oauth-meeting-bots |
| `POST /api/v1/zoom_rtms` | Start a Zoom RTMS connection session with no bot (zoom_rtms block). US region; enabled per account. | https://docs.meetstream.ai/guides/app-integrations/zoom-rtms-connection |
| `GET /api/v1/zoom_rtms/{bot_id}` | Get a Zoom RTMS session: status, status_changes, recordings. | https://docs.meetstream.ai/guides/app-integrations/zoom-rtms-connection |
| `POST /api/v1/zoom_rtms/{bot_id}/leave` | End a Zoom RTMS session (idempotent). | https://docs.meetstream.ai/guides/app-integrations/zoom-rtms-connection |
| `GET /api/v1/calendar/get_events` | Return calendar events already synced, without calling the calendar provider. | https://docs.meetstream.ai/guides/calendar-integrations/google-calendar-oauth-setup |

## Retired routes

| Method and path | Status | Note |
|---|---|---|
| `GET /api/v1/zoom/zak-token` | 410 | Retired 15 Sep 2026; send zoom.zak_url (a token URL you host) on create_bot. |
| `GET /api/v1/zoom/obf-token` | 410 | Retired 15 Sep 2026; send zoom.obf_url (a token URL you host) on create_bot. |

## Dashboard only, no API

| What | Note | Docs |
|---|---|---|
| Custom storage destinations (S3, OSS, R2) | Configure in the dashboard; pass storage_id on create_bot. | https://docs.meetstream.ai/guides/features/custom-storage-configurations/overview |
| Workspace webhook endpoints and their signing secrets | Configure > Webhooks; the secret is shown once. | https://docs.meetstream.ai/guides/webhooks/workspace-webhooks |
| API keys | Created by the dashboard, or by meetstream login / MCP sign-in. | https://docs.meetstream.ai/guides/get-started/dashboard-setup |
