---
name: setup-google-workspace
description: "Set up or repair Google's official Workspace MCP servers (Drive, Docs, Sheets, Slides, Gmail, Calendar, Chat, Tasks, People): Google Cloud project, MCP APIs, OAuth client, host registration, and long-lived offline-refresh sign-in. Use when installing Google Workspace MCP servers for the first time, adding a missing gws-*/google-* server, or fixing 1-hour token expiration or 7-day Testing revocation."
---

# Setup Google Workspace MCP Servers

Guided, end-to-end setup and repair for all 9 official Google Workspace HTTP MCP servers (`gws-*` on OpenMausBot, or `google-*` on other MCP hosts).

## Operating mode: Browser-first, manual fallback

Before starting Step 2, check which browser automation tools are mounted in this session (for example OpenMausBot's built-in Browser tab / `agent_browser_*`, `chrome-devtools`, or Playwright):

- **Browser tool available (preferred):** Navigate Google Cloud Console and OAuth consent pages yourself, inspect each page after every click, and execute every repeatable step directly. Pause and hand control to the user **only** for human-only gates: Google sign-in, 2FA/passkey, CAPTCHA, Terms acceptance, or copying the OAuth Client Secret into the host's secure store. Verify the resulting page state before marking any step done.
- **No browser tool available (or blocked by organization policy):** Switch to **Guided Manual Mode**. Give the user one concrete step at a time with the exact URL, exact button/menu labels, and a checkable confirmation before moving to the next step.

### Non-negotiable secret hygiene (both modes)

- Never ask the user to paste OAuth client secrets, access tokens, or refresh tokens into chat.
- Never print, echo, log, or screenshot secret values or token strings.
- Store credentials only through the host's secure credential/MCP settings or a `0600` local token store, and verify health with boolean field presence (`has_refresh_token`) plus a live read-only API call.

---

## Step 1 — Audit existing servers & lock scope

1. Inspect currently configured `gws-*` / `google-*` MCP servers and which ones are already signed in vs missing or expired.
2. Confirm three choices (use sensible defaults if the user has no preference):
   - **Services:** Core 7 (`drive`, `docs`, `sheets`, `slides`, `gmail`, `calendar`, `chat`) or all 9 (adding `tasks`, `people`).
   - **Naming prefix:** `gws-*` on OpenMausBot, `google-*` on other MCP hosts.
   - **Endpoint mode:**
     - **Self-mode (`/mcp/v1self`, recommended default):** disables external send/reply/forward/delete actions where supported (Gmail/Chat stay draft-only; Calendar omits `delete_event`). `people` always uses `/mcp/v1`.
     - **Full mode (`/mcp/v1`):** enables direct send, reply, forward, and delete tools.

**Completion criterion:** Target server list, naming prefix, and endpoint mode are decided, and any already-working servers are identified so they are not re-done unnecessarily.

---

## Step 2 — Create/select Google Cloud project & enable official MCP APIs

- **Browser path:** Open `https://console.cloud.google.com/apis/library` in the browser tool. Select an existing project or create a dedicated one (e.g., `google-workspace-mcp`), then enable the official MCP API for each selected service. (If an authenticated `gcloud` CLI is available and allowed, you may also inspect/enable APIs via `gcloud`.)
- **Manual fallback:** Give the user `https://console.cloud.google.com/apis/library` and ask them to select/create their project and enable each required MCP API:
  - Google Drive MCP API
  - Google Docs MCP API
  - Google Sheets MCP API
  - Google Slides MCP API
  - Gmail MCP API
  - Google Calendar MCP API
  - Google Chat MCP API
  - Google Tasks MCP API *(if selected)*
  - People MCP / People API *(if selected)*

**Completion criterion:** Every selected service's MCP API shows **Enabled** in the chosen Google Cloud project.

---

## Step 3 — Configure Google Auth Platform Audience (prevent 7-day revocation)

- **Browser path:** Open `https://console.cloud.google.com/auth/audience` (**Google Auth Platform → Audience**).
- **Manual fallback:** Give the user the URL above and the exact selection below.
- Choose the publishing/audience mode:
  - **Google Workspace organization account:** select **`Internal`** (no 7-day token expiry, no external app review).
  - **Personal / single-creator use:** select **`Personal`** (or **`In production`** when publishing).
  - **Do not leave daily-driver setups in `External / Testing`:** Google automatically revokes refresh tokens after 7 days in `Testing` mode.

**Completion criterion:** The Audience page displays `Internal`, `Personal`, or `In production` (not `Testing`).

---

## Step 4 — Create one shared OAuth 2.0 Client

All 9 Google Workspace MCP servers share a single OAuth client:

- **Browser path:** Open `https://console.cloud.google.com/auth/clients` → **Create client**:
  1. Application type: **Desktop app**.
  2. Name it clearly (e.g., `OpenMausBot Workspace MCP`).
  3. Check **Use this client for an AI-powered agent** if shown.
  4. Click **Create**. Copy the **Client ID**; do **not** screenshot or paste the **Client Secret** into chat — prompt the user to enter/store the Client Secret directly into the host's secure MCP/credential UI.
- **Manual fallback:** Give the user the exact 4 steps above and wait until they confirm the Client ID and Client Secret are saved in their password manager or host secret store.
- **Propagation note:** Google notes that newly created OAuth clients can take 5 minutes to a few hours to propagate. If sign-in fails immediately after creation, wait a few minutes before assuming misconfiguration.

**Completion criterion:** One Desktop OAuth client exists in the project and its Client ID + Client Secret are stored securely in the host (never in chat or git).

---

## Step 5 — Register the HTTP MCP servers in the host

Register each selected server with the exact verified endpoint below:

| Service | OpenMausBot name | Generic name | Self-mode endpoint (recommended) | Full-mode endpoint |
|---|---|---|---|---|
| Drive | `gws-drive` | `google-drive` | `https://drivemcp.googleapis.com/mcp/v1self` | `https://drivemcp.googleapis.com/mcp/v1` |
| Docs | `gws-docs` | `google-docs` | `https://docsmcp.googleapis.com/mcp/v1self` | `https://docsmcp.googleapis.com/mcp/v1` |
| Sheets | `gws-sheets` | `google-sheets` | `https://sheetsmcp.googleapis.com/mcp/v1self` | `https://sheetsmcp.googleapis.com/mcp/v1` |
| Slides | `gws-slides` | `google-slides` | `https://slidesmcp.googleapis.com/mcp/v1self` | `https://slidesmcp.googleapis.com/mcp/v1` |
| Gmail | `gws-gmail` | `google-gmail` | `https://gmailmcp.googleapis.com/mcp/v1self` | `https://gmailmcp.googleapis.com/mcp/v1` |
| Calendar | `gws-calendar` | `google-calendar` | `https://calendarmcp.googleapis.com/mcp/v1self` | `https://calendarmcp.googleapis.com/mcp/v1` |
| Chat | `gws-chat` | `google-chat` | `https://chatmcp.googleapis.com/mcp/v1self` | `https://chatmcp.googleapis.com/mcp/v1` |
| Tasks | `gws-tasks` | `google-tasks` | `https://tasksmcp.googleapis.com/mcp/v1self` | `https://tasksmcp.googleapis.com/mcp/v1` |
| People | `gws-people` | `google-people` | `https://people.googleapis.com/mcp/v1` | `https://people.googleapis.com/mcp/v1` |

- **On OpenMausBot:** Register servers via the host's MCP server setup tool/settings, attaching the shared OAuth Client ID and secure Client Secret reference.
- **On other hosts (Claude Code / Codex / generic MCP clients):** Add each HTTP MCP server entry with its endpoint and OAuth client config using the host's native CLI/settings UI.

**Completion criterion:** Every selected server is listed in the host's active MCP configuration with the exact endpoint above.

---

## Step 6 — Sign in & verify long-lived refresh tokens (`access_type=offline`)

1. Sign in once per registered server using the host's OAuth sign-in button (or complete consent in the browser tool).
2. **Verify refresh-token persistence (critical Google OAuth check):**
   - Google access tokens expire in ~60 minutes. A connection stays signed in past 1 hour **only** if Google issued a `refresh_token`.
   - Google ignores the generic `offline_access` scope alone; it issues a `refresh_token` **only** when the authorization URL includes `access_type=offline` (plus `prompt=consent` if the account already authorized the client earlier).
   - Check (without printing any token values!) whether each server's stored OAuth record contains a non-empty `refresh_token` field.
3. **If the host's default sign-in did NOT obtain a refresh token (sessions drop after 1 hour):**
   - **Browser-assisted loopback recovery (preferred when shell + browser tool are available):**
     1. Back up the host's existing OAuth token file before touching it.
     2. Build each server's Google OAuth authorization URL with `access_type=offline&prompt=consent`, the server's exact scopes, and a local loopback callback (`http://127.0.0.1:<port>`).
     3. Open the authorization URL in the browser tool, complete consent (pausing for the user only if Google asks to sign in or approve 2FA), and exchange the returned authorization code directly with Google into the host's token file (`chmod 0600`) — never echoing secrets or tokens to stdout or chat.
     4. Verify every enabled server now has a `refresh_token` (boolean check only) and a direct HTTP 200 read check.
     5. Delete any temporary callback script and temporary auth URL file immediately.
     6. **Have the user restart the host application once** so the running process loads the updated token file from disk (an unrestarted session keeps using the old in-memory tokens and falsely returns `401`).
   - **Manual fallback (no browser/shell automation):** Tell the user to complete sign-in through an OAuth client that sends `access_type=offline` (or reconnect via the host's built-in Google integration if available), then restart the host app.

**Completion criterion:** Every enabled server is `signed-in`, has a stored `refresh_token`, temporary artifacts are deleted, and the host app has been restarted if the local token store was updated on disk.

---

## Step 7 — Live read-only smoke test (final verification)

After sign-in (and after the app restart if Step 6 wrote tokens on disk), run **one lightweight read-only call** against every enabled server:

| Server | Read-only smoke test |
|---|---|
| `gws-gmail` | `list_labels` |
| `gws-drive` | `list_recent_files` (`pageSize: 1`, `excludeContentSnippets: true`) |
| `gws-calendar` | `list_events` (`pageSize: 1`) |
| `gws-chat` | `search_conversations` (`pageSize: 1`) |
| `gws-people` | `get_user_profile` |
| `gws-docs` | `read_doc` on one recent Google Doc ID returned by Drive |
| `gws-sheets` | `get_spreadsheet` (`fields: ["properties.title"]`, `includeGridData: false`) on one recent Sheet ID |
| `gws-slides` | `read_presentation` with a minimal field mask (`["revisionId,title"]`) on one recent deck ID |
| `gws-tasks` | List task lists (check live schema first) |

Report the exact live result count (`N/N` passing), any service that still needs sign-in or admin approval, and whether long-lived refresh is confirmed.

**Completion criterion:** All enabled servers return live data with zero authentication errors.

---

## Fast troubleshooting

| Symptom | Root cause | Fix |
|---|---|---|
| Works for ~1 hour then fails with `401` | Host sign-in omitted `access_type=offline`, so no `refresh_token` was issued | Run Step 6 offline-refresh recovery (`access_type=offline&prompt=consent`), verify `refresh_token` exists, and restart the host app. |
| Still returns `401` right after updating local OAuth tokens | Host app still holds old tokens in memory | Restart the host app once, then re-run Step 7. |
| Fails with `invalid_grant` after 7 days | Google Auth Platform Audience is still `External / Testing` | Switch Audience to `Internal`, `Personal`, or `In production` (Step 3), then re-auth once. |
| `403: API has not been used in project … or it is disabled` | That service's MCP API is not enabled in the OAuth client's project | Enable the named API in Step 2 and wait a few minutes for propagation. |
| `403` / blocked by organization | Google Workspace admin restricts third-party/custom OAuth apps | Ask the Workspace admin to trust the OAuth Client ID in Admin Console → Security → API controls → App access control. |
| `redirect_uri_mismatch` | OAuth client type is Web instead of Desktop, or callback URI differs | Use a **Desktop app** OAuth client (Step 4) or register the host's exact callback URI. |
