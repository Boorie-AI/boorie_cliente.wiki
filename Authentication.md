# Authentication (OAuth2: Microsoft & Google)

Boorie supports OAuth2 sign-in with Microsoft and Google, giving the app access to provider APIs (Outlook/Mail, Calendar, OneDrive/Drive, Gmail) from inside the Electron desktop client — without relying on a browser-based redirect flow.

This page summarizes the architecture implemented under `electron/services/auth/`, `electron/services/security/`, `electron/handlers/auth.handler.ts`, and the frontend `src/stores/authStore.ts` / `src/components/settings/tabs/AccountsTab.tsx`.

## Architecture Overview

```
Frontend (React)                Electron Main Process              Storage
─────────────────                ─────────────────────              ───────
AccountsTab.tsx          IPC     auth.handler.ts            Prisma   AuthToken
  └─ useAuthStore  ───────────►   ├─ MicrosoftAuthService   ──────►  UserProfile
     (Zustand)                    ├─ GoogleAuthService               (SQLite)
                                   ├─ OAuthWindowManager
                                   ├─ OAuthCallbackServer
                                   └─ TokenRefreshService
                                          │
                                          ▼
                                  TokenSecurityService
                                  (Electron safeStorage)
```

- **Frontend**: `AccountsTab.tsx` renders connect/disconnect controls and connection status; all state is owned by the Zustand `authStore` (`connectMicrosoft`, `connectGoogle`, `disconnect`, `testConnection`, `refreshProviderStatus`, etc.)
- **IPC layer**: `electron/handlers/auth.handler.ts` exposes the operations below over `ipcMain.handle`
- **Provider services**: `MicrosoftAuthService` and `GoogleAuthService` (`electron/services/auth/`) each own their OAuth configuration and token exchange logic
- **OAuth window manager**: `OAuthWindowManager` (`electron/services/auth/oauth.window.manager.ts`) opens an isolated `BrowserWindow` for the provider's consent screen
- **Local callback server**: `OAuthCallbackServer` (`electron/services/auth/oauth.callback.server.ts`) is a small local HTTP server (default port `8020`) that receives the OAuth redirect and resolves the pending authorization code/state — this is what the redirect URIs below point to
- **Token refresh**: `TokenRefreshService` (`electron/services/auth/token.refresh.service.ts`) schedules automatic refresh 5 minutes before a token's expiration
- **Token security**: `TokenSecurityService` (`electron/services/security/token.security.service.ts`) encrypts/decrypts tokens using Electron's OS-level `safeStorage` API before they touch the database

## IPC API

`auth.handler.ts` registers the following `ipcMain.handle` channels (note these use hyphenated names, not dot notation):

| Channel | Purpose |
|---|---|
| `auth-microsoft-login` | Start the Microsoft OAuth flow |
| `auth-google-login` | Start the Google OAuth flow |
| `auth-logout` | Disconnect a provider and clear its stored tokens |
| `auth-get-tokens` | Retrieve current tokens for a provider |
| `auth-refresh-token` | Force a token refresh |
| `auth-validate-token` | Check whether a stored token is still valid |
| `auth-get-user-profile` | Get the connected user's profile |
| `auth-get-active-profiles` | List all currently active connected profiles |
| `auth-get-connection-status` | Get per-provider connection status |
| `auth-test-connection` | Verify connectivity to the provider's API with the stored token |

## OAuth Flow

1. User clicks "Connect Microsoft" / "Connect Google" in `AccountsTab`
2. The renderer calls the corresponding `auth-*-login` IPC channel
3. `OAuthWindowManager` opens a dedicated, isolated `BrowserWindow` pointed at the provider's authorization URL (with a CSRF `state` parameter)
4. The provider redirects to `http://localhost:8020/...`, which is handled by the locally running `OAuthCallbackServer` rather than parsed out of the window's URL bar
5. The callback server resolves the pending promise with the authorization code, and the OAuth window is closed
6. The provider's `AuthService` exchanges the code for access/refresh tokens
7. Tokens are encrypted via `TokenSecurityService` (Electron `safeStorage`) and persisted in the `AuthToken` table
8. `TokenRefreshService` schedules an automatic refresh 5 minutes before expiration
9. The renderer is notified and `AccountsTab` shows the "Connected" state with the profile name/email

### Microsoft OAuth

Configured in `MicrosoftAuthService` (`electron/services/auth/microsoft.auth.service.ts`):

- Default authority: `https://login.microsoftonline.com/common`
- Default redirect URI: `http://localhost:8020/auth/callback`
- Scopes: `User.Read`, `Mail.Read`, `Mail.Send`, `Calendars.ReadWrite`, `Files.ReadWrite.All`, plus `offline_access` (required to receive a refresh token)
- Environment variables: `MS_CLIENT_ID` (required), `MS_AUTHORITY` (optional override), `MS_REDIRECT_URI` (optional override)

### Google OAuth

Configured in `GoogleAuthService` (`electron/services/auth/google.auth.service.ts`):

- Default redirect URI: `http://localhost:8020/auth/google/callback`
- Scopes: `userinfo.profile`, `userinfo.email`, `gmail.readonly`, `gmail.send`, `calendar`, `drive.file`
- Environment variables: `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` (both required), `GOOGLE_REDIRECT_URI` (optional override)

If the relevant client ID/secret environment variables are not set, the corresponding service logs a warning and `authenticate()` returns a clear "not configured" error instead of attempting the flow.

### Required Environment Variables

```env
# Microsoft OAuth
MS_CLIENT_ID=your_microsoft_app_client_id
# MS_AUTHORITY=https://login.microsoftonline.com/common   # optional override
# MS_REDIRECT_URI=http://localhost:8020/auth/callback      # optional override

# Google OAuth
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
# GOOGLE_REDIRECT_URI=http://localhost:8020/auth/google/callback  # optional override
```

These are not currently listed in `.env.example`; add them to your local `.env` if you need OAuth working in your build. Note the redirect host/port (`localhost:8020`) must match what's registered in the Azure AD app registration / Google Cloud OAuth client, since both providers validate the redirect URI exactly.

## Database Schema

Two Prisma models (SQLite, see `prisma/schema.prisma`) back this feature:

```prisma
model AuthToken {
  id           String    @id @default(cuid())
  provider     String    // 'microsoft' | 'google'
  tokenType    String    // 'access' | 'refresh' | 'id'
  accessToken  String    // Encrypted
  refreshToken String?   // Encrypted
  expiresAt    DateTime?
  createdAt    DateTime  @default(now())
  updatedAt    DateTime  @updatedAt

  @@unique([provider, tokenType])
  @@map("auth_tokens")
}

model UserProfile {
  id         String   @id @default(cuid())
  provider   String   // 'microsoft' | 'google'
  providerId String   // User ID from provider
  email      String
  name       String?
  pictureUrl String?
  isActive   Boolean  @default(true)
  metadata   String?  // Additional profile data as JSON
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt

  @@unique([provider, providerId])
  @@map("user_profiles")
}
```

`accessToken` / `refreshToken` are stored **encrypted** — never plaintext.

## Security

- **Encryption at rest**: tokens are encrypted with Electron's `safeStorage` (OS-level: Keychain on macOS, DPAPI on Windows, libsecret on Linux) before being written to the SQLite database
- **No direct renderer access**: tokens are only ever reachable through authenticated IPC handlers; the renderer process never sees raw token values it isn't explicitly given
- **Isolated OAuth windows**: the OAuth `BrowserWindow` is separate from the main application window and is closed immediately after the flow completes
- **CSRF protection**: a random `state` parameter is generated and validated on each flow
- **Local-only callback server**: the callback HTTP server binds to `localhost` only and is torn down/idle outside of an active OAuth flow, with a 5-minute timeout on pending callbacks
- **Automatic cleanup**: tokens are cleared from the database on logout

## Other Implementation Details Worth Knowing

- The `electron/services/auth/` and `electron/services/security/` directory layout, and the `AuthToken`/`UserProfile` Prisma models, match what was originally proposed in the project's internal OAuth implementation plan — the plan was carried out essentially as designed.
- Automated tests (unit tests for the auth services, integration tests for the full OAuth flow) are not yet present in the repository; if you're contributing in this area, adding coverage under `electron/services/auth/` would be valuable (see the "Contributing" wiki page for how to run `npm test`).
- For OAuth application setup on the provider side:
  - **Microsoft Entra ID (Azure AD)**: register an application, configure the redirect URI (must match `MS_REDIRECT_URI`/the default `http://localhost:8020/auth/callback`), grant the Microsoft Graph permissions listed above, and obtain a client ID.
  - **Google Cloud Console**: create an OAuth 2.0 client, configure the authorized redirect URI (must match `GOOGLE_REDIRECT_URI`/the default `http://localhost:8020/auth/google/callback`), enable the Gmail/Calendar/Drive APIs you need, and configure the OAuth consent screen.

## See Also

- "Configuration" — full list of environment variables used by Boorie
- "Architecture-Overview" — how the IPC/handler layer fits into the rest of the app
