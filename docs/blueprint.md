# Gmail Auto-Creator — Bot specification

**Archetype:** custom

**Voice:** professional and secure — write every user-facing message, button label, error, and empty state in this voice.

A Telegram bot that creates Gmail accounts on demand with user-provided details, enforces daily creation caps, and securely stores credentials for private retrieval in user chats.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- individual users needing multiple Gmail accounts for personal use

## Success criteria

- User receives Gmail credentials in private Telegram chat after successful creation
- Daily account creation cap enforced per user
- Secure storage and retrieval of account records

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open main menu with account creation and management options
- **Create Account** (button, actor: user, callback: account:create) — Initiate Gmail account creation workflow
  - inputs: email username, password, full name, phone number, recovery email
  - outputs: creation confirmation with credentials
- **List Accounts** (button, actor: user, callback: accounts:list) — View created accounts and request details/deletion
  - inputs: account identifier
  - outputs: account details or deletion confirmation

## Flows

### Account Creation
_Trigger:_ button:account:create

1. Prompt for email username
2. Request password
3. Collect full name
4. Get phone number
5. Optional recovery email
6. Validate inputs
7. Check daily cap
8. Attempt account creation
9. Store credentials securely
10. Send confirmation to user

_Data touched:_ User, Account request, Gmail account record, Daily usage record

### Account Management
_Trigger:_ button:accounts:list

1. Display account list
2. Show account details on request
3. Handle deletion requests

_Data touched:_ Gmail account record, Daily usage record

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Telegram user identified by ID
  - fields: telegram_id, daily_cap
- **Account request** _(retention: session)_ — User-submitted account creation request
  - fields: email_username, password, full_name, phone_number, recovery_email
- **Gmail account record** _(retention: persistent)_ — Stored account credentials and metadata
  - fields: email, password, full_name, phone, recovery_email, created_at, status
- **Daily usage record** _(retention: persistent)_ — Per-user account creation counter
  - fields: user_id, count, reset_timestamp

## Integrations

- **Telegram** (required) — Private messaging and UI
- **Gmail account creation path** (required) — Account registration implementation
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Adjust daily account creation cap
- View audit logs of account creation attempts
- Configure credential encryption policies

## Notifications

- Account creation confirmation with credentials
- Daily cap reached warning
- Error messages with retry guidance

## Permissions & privacy

- Credentials stored encrypted at rest
- Access restricted to private Telegram chats
- No third-party data sharing

## Edge cases

- User exceeds daily account cap
- Invalid input format during account creation
- Gmail provider blocks account creation attempt
- Request for non-existent account details

## Required tests

- Verify daily cap enforcement blocks excess requests
- Confirm credentials delivery only through private chat
- Validate input validation prevents invalid account creation

## Assumptions

- Gmail account creation uses standard registration flow
- Calendar-day tracking for daily cap
- User-provided details are sufficient for account creation
