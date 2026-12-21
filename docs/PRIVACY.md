# Privacy Policy & Data Transparency Declaration

| Document Metadata | Details |
| :--- | :--- |
| **Product Name** | PromptVault |
| **Official Repository** | [https://github.com/SagarBiswas-MultiHAT/promptVault](https://github.com/SagarBiswas-MultiHAT/promptVault) |
| **Live PWA URL** | [https://promptvault.multihat.dev](https://promptvault.multihat.dev) |
| **Author / Maintainer** | Sagar Biswas (@SagarBiswas-MultiHAT) / MultiHAT ([https://multihat.dev](https://multihat.dev)) |
| **Version** | v3.1.0 (Production Baseline) |
| **Effective Date** | March 2026 |
| **License** | Apache-2.0 |
| **Reference Documents** | [threat-model.md](file:///o:/github/promptVault-MAX/promptVault-engine/docs/04-security/threat-model.md), [srs.md](file:///o:/github/promptVault-MAX/promptVault-engine/docs/02-requirements/srs.md), [architecture.md](file:///o:/github/promptVault-MAX/promptVault-engine/docs/03-architecture/architecture.md), [crypto.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/utils/crypto.ts) |

---

## 1. Executive Privacy Pledge

PromptVault is an open-source, client-encrypted AI prompt management workbench and local vault. It was engineered from day one with a strict **local-first, zero-knowledge privacy philosophy**:

- **Your prompts belong entirely to you.**
- **Your prompts, prompt titles, tags, and categories are NEVER tracked, inspected, or sold.**
- **All prompt editing, searching, and template variable substitutions occur 100% on your local device.**
- **Encryption keys and PINs never leave your device.**
- **You do not need to create an account, register an email, or submit personal information to use PromptVault locally.**

Confidentiality is paramount for prompt engineers, software developers, researchers, and creators who handle proprietary business logic, sensitive trade secrets, or personal creative thoughts. This document details our exact data handling practices, security boundaries, and technical guarantees across every subsystem.

---

## 2. The Zero-Prompt-Tracking Guarantee

We make an absolute, unconditional technical guarantee regarding your prompt data:

1. **Zero Prompt Telemetry**: PromptVault does **not** transmit, record, or track your prompt text, prompt titles, category names, tags, or dynamic `{{variable}}` values to any analytics system, telemetry pipeline, or advertising network.
2. **Zero Search Query Logging**: Search queries typed into the search bar or Command Palette (`Cmd+K` / `Ctrl+K`) are evaluated exclusively in active browser memory using in-memory fuzzy matching. They are never logged or sent to an external server.
3. **Zero Keystroke or Typing Capture**: We do not record user keystrokes, typing rhythms, or editing activity.
4. **Zero Key or Secret Transmission**: Your Master Vault Key, Numeric PIN, Passphrase, and Emergency Recovery Key never touch any remote server or analytics service.
5. **Zero Plaintext on Blockchains**: Decentralized on-chain provenance anchoring stores strictly 32-byte cryptographic hashes (`promptIdHash`, `contentHash`, `bodyHash`). Zero plaintext titles, bodies, tags, or categories ever touch any public blockchain ledger.
6. **Zero Plaintext License Storage**: Commercial license device registries (`public.license_activations` and local `NativeActivationStore`) and regional payment fulfillment records (`public.bd_sms_payments.fulfillment_ref`) store strictly SHA-256 hashes of license keys (`license_key_hash` or `sha256:<hex>`), ensuring that raw commercial license keys are never stored in the database or local activation file.
7. **Cryptographic Hardening**:
   - Key derivation utilizes PBKDF2-SHA-256 with **1,200,000 iterations for Numeric PINs** (minimum 6 digits when creating a new vault; 4+ digits supported when unlocking legacy vaults) and **600,000 iterations for Passphrases** (minimum 15 characters when creating a new vault).
   - Authenticated encryption relies on **AES-256-GCM Envelope Encryption (v2)** with a 16-byte random salt, 12-byte random IV, and domain-separated Authenticated Additional Data (AAD) binding (`promptvault:v1:wrapper:<slot>:<mode>:<iterations>` for key wrappers and `promptvault:v1:payload:<mode>:<iterations>:<primaryWrapper>:<recoveryWrapper>` for payloads) via the browser Web Crypto API (`crypto.subtle`).

---

## 3. What Analytics Are Used and Why

PromptVault uses lightweight, privacy-configured **Google Analytics 4 (GA4)** for aggregate client traffic measurement (and CSP allowlists Cloudflare Web Analytics / Insights headers if enabled at the edge on hosted domains).

### 3.1 Purpose of Analytics
As an open-source project, aggregate visit metrics help the maintainer:
- Understand high-level site reach (total page view counts and general growth trends).
- Identify popular browser platforms and device form-factors (e.g. Chrome vs Safari, desktop vs mobile) to prioritize compatibility fixes and performance optimizations.
- Measure referral pathways (e.g. GitHub, product directories, social links).

### 3.2 What Is Collected (Aggregated and Anonymous)
- Anonymous page view counts and routing paths (e.g. visit to `/`).
- General device attributes (operating system family, browser type, screen resolution bracket).
- Approximate geographic origin (country or region level).
- Referrer URL (the site or link that directed you to PromptVault).

### 3.3 What Is Explicitly Excluded
- **No prompt text, titles, bodies, tags, or categories.**
- **No search terms or filter selections.**
- **No variable values or customized clipboard contents.**
- **No encryption secrets, salts, IVs, or ciphertexts.**
- **No user identification tokens or personal identifiers.**

### 3.4 Technical Privacy Safeguards in Analytics Configuration
In the client initialization script ([gtag-init.js](file:///o:/github/promptVault-MAX/promptVault-engine/public/gtag-init.js)), the following privacy-preserving flags are strictly enforced:
- **IP Anonymization**: IP addresses are masked and anonymized by default.
- **Google Signals Disabled**: Cross-device tracking via Google account profiles (`allow_google_signals: false`) is disabled.
- **Ad Personalization Disabled**: Ad personalization signals (`allow_ad_personalization_signals: false`) are disabled.
- **Restricted Data Processing**: Data processing is restricted (`restricted_data_processing: true`).
- **Deferred Script Loading**: The analytics script is deferred until after initial interaction or idle time, ensuring it does not compete with main-thread hydration or local vault operations.

### 3.5 Full Support for Ad Blockers and Privacy Extensions
PromptVault is built with progressive enhancement. If you use an ad blocker (such as uBlock Origin, Brave Shields, Privacy Badger, or Pi-hole) or disable JavaScript for analytics, **PromptVault will continue to function 100% normally**. No features, encryption locks, or sync functions depend on analytics scripts.

---

## 4. AI Prompt Doctor and External AI Providers

PromptVault includes an optional AI Prompt Doctor that evaluates prompt structure, scores clarity across an 8-point rubric, and suggests rewrites.

### 4.1 On-Demand Operation Only
Prompts are **never** transmitted to an AI provider automatically. Data is sent only when you explicitly click the **"Analyze"** or **"Improve"** button in the AI Assistant interface.

### 4.2 Stateless Proxy Courier
Requests are routed through a lightweight Express server (`/api/suggest`):
- The server acts solely as a stateless proxy courier to shield private API keys from the browser.
- The server does **not** write prompt text to a database, disk, or persistent log file.
- The server maintains a short-lived in-memory cache (30-minute TTL, maximum 200 entries) solely to return fast evaluations for identical prompts without incurring redundant network costs.
- The server enforces a strict 64 KB memory buffer cap on incoming JSON bodies, rejecting oversized payloads.

### 4.3 Upstream AI Providers
Depending on your server configuration (`server/config.ts`), AI evaluations are processed by:
- **Google Gemini API** (default `gemini-3.6-flash`, configurable via `GEMINI_MODEL`)
- **Groq Cloud API** (default `qwen/qwen3.8-27b`, configurable via `GROQ_MODEL`)

Both Google Cloud and Groq operate commercial API tiers with enterprise data terms stating that customer prompt inputs submitted through paid or commercial developer API endpoints are not used to train public foundation models.

If you do not wish to send prompt text to third-party AI services, simply do not click the AI Doctor buttons, or run PromptVault without configuring AI API keys.

---

## 5. Browser Extension (Manifest V3) Privacy and Isolation

The PromptVault browser extension is distributed through Microsoft Edge Add-ons. An experimental Firefox package is built for local compatibility testing, but is not ready for public release because production API access needs a secure Firefox-origin design. The extension provides in-chat prompt insertion, quick access overlays, and user-initiated web clipping on supported AI platforms (ChatGPT, Claude, Gemini, DeepSeek, and Perplexity).

### 5.1 Closed Shadow DOM UI Isolation
The extension injects its QuickPicker interface ([content.tsx](file:///o:/github/promptVault-MAX/promptVault-engine/src/extension/content.tsx)) using a **closed Shadow DOM** (`#promptvault-extension-root`). This prevents scripts running on host pages from inspecting, modifying, or reading PromptVault UI elements, prompt text, or search queries.

### 5.2 Session Key Bridge Security
- When you unlock your vault in the web application or popup, the active session Data Encryption Key (DEK) is temporarily held in memory.
- The extension bridge ([sessionBridge.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/extension/sessionBridge.ts)) restricts access via `storage.session.setAccessLevel({ accessLevel: 'TRUSTED_CONTEXTS' })` in Edge. Firefox does not expose that method; its `storage.session` is restricted to privileged extension contexts by default, and the Firefox build fails closed for unknown browser environments.
- Untrusted content scripts and host page JavaScript cannot read the session key (enforcing security invariants SEC-03 and SEC-05).

### 5.3 Web Clipping Privacy
- When using the web clipping feature, PromptVault captures **only the specific text you highlight and select**.
- The extension does **not** capture or record your browsing history, cookies, surrounding webpage DOM, or background browser tabs.
- When the vault is unlocked, saved selections are encrypted immediately via AES-256-GCM into `prompt-vault-data`. If you clip text while the vault is locked, selections are held temporarily in volatile, trusted extension session memory (`chrome.storage.session` under `prompt-vault-pending-clips`, capped at 100 clips and 100,000 characters each and validated by `parsePendingClips` schema checks). Closing the browser before unlocking clears unencrypted session clips; legacy entries from older versions in `chrome.storage.local` are migrated or flushed and deleted on unlock ([background.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/extension/background.ts), [pendingClips.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/extension/pendingClips.ts)).
- The extension does not send clipped text, saved prompts, or browsing history automatically. Prompt content is sent to the configured AI service only after you explicitly start an Analyze or Improve request. Optional Google sign-in and cloud sync, license activation, and payment claims send the information needed for those user-started operations to the relevant PromptVault services.
- Firefox's manifest declares no data collection as required for core operation. Its optional data categories cover authentication details, payment information, identifying details, and website content that users choose to submit through the optional features described above.
- The production API enforces an exact origin allowlist. Firefox extension page origins use a browser-internal `moz-extension://` identifier, so the current server configuration cannot safely allowlist every end-user installation. No wildcard exception has been added; Firefox API-dependent features require a compatible server-side authorization design before public release.

---

## 6. Zero-Knowledge Notification Center and Broadcasts

PromptVault v3.1.0 features an integrated notification center for system announcements, product updates, and security advisories.

### 6.1 Anonymous Broadcast Delivery
- The notification feed is served via a public GET endpoint ([notifications.ts](file:///o:/github/promptVault-MAX/promptVault-engine/server/routes/notifications.ts)).
- The endpoint is completely read-only and unauthenticated.
- It requires **no user accounts, no device identifiers, no session cookies, and no tracking tokens**.

### 6.2 Client-Side Read State
- When you mark a notification as read or dismiss it, this state is recorded **strictly inside your local browser storage** (`prompt-vault-notifications`).
- PromptVault never sends read receipts, acknowledgement pings, or click telemetry back to the server. Your reading habits remain entirely private.

---

## 7. Commercial Subscriptions and Licensing Privacy

PromptVault offers optional commercial subscriptions (Pro, Ultra, Team) for power users and organizations requiring higher limits and team synchronization.

### 7.1 In-Browser Digital Signature Verification
- Commercial entitlements are cryptographically signed on the server with an **ECDSA P-256 private key** using IEEE P1363 signatures over a versioned v2 payload binding the server-assigned verification timestamp (`verifiedAtMs`) and 7-day offline grace ceiling (`graceUntilMs`).
- License verification takes place locally inside your browser using the public key, requiring zero recurring telemetry pings during the signed 7-day offline grace window. Missing or expired timestamps fail closed.

### 7.2 Minimalist Device Activation
- When activating a multi-device license, PromptVault generates an anonymous device identifier using a client-side UUID instance ID.
- In both the server-side activation registry ([0003_license_activations.sql](file:///o:/github/promptVault-MAX/promptVault-engine/supabase/migrations/0003_license_activations.sql)) and the self-hosted local fallback (`NativeActivationStore`, persisted with mode `0o600`), license keys are strictly stored as lowercase 64-character SHA-256 hashes, ensuring that raw license keys are never stored at rest.
- We do **not** harvest hardware serial numbers, MAC addresses, IP histories, or personal device profiling data.
- The Free tier requires zero registration, zero credit cards, and zero personal information.

---

## 8. Zero-Knowledge Blockchain Prompt Provenance Privacy

PromptVault integrates decentralized on-chain provenance anchoring via Ethereum Sepolia smart contract `PromptProvenance.sol` ([PromptProvenance.sol](file:///o:/github/promptVault-MAX/promptVault-engine/contracts/PromptProvenance.sol)).

### 8.1 Zero Plaintext on Public Ledgers
- The smart contract stores strictly **32-byte cryptographic hashes**:
  1. `promptIdHash`: `SHA-256("promptvault:provenance:v1:id:" + promptId)`
  2. `contentHash`: `SHA-256("promptvault:provenance:v1:content:" + canonicalJson)`
  3. `bodyHash`: `SHA-256("promptvault:provenance:v1:body:" + normalizedBody)`
- **Zero bytes** of prompt titles, prompt bodies, tags, variable placeholders, or user identities ever touch any public blockchain network.
- Hashing occurs client-side in the browser via native WebCrypto ([promptHashService.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/modules/provenance/services/promptHashService.ts)).
- External observers monitoring Ethereum Sepolia blocks see only opaque 32-byte hex digests. Proving prior art requires possessing the original plaintext, mathematically preserving confidentiality.
- Write anchoring (`POST /api/provenance/anchor`) requires authentication via either a Supabase session JWT or a valid server-signed v2 license entitlement and is rate-limited per principal and IP, while status and verification endpoints remain public and read-only.

---

## 9. Bangladesh Local SMS Payments Privacy

For creators and developers in Bangladesh purchasing licenses via bKash or Nagad, PromptVault provides an automated SMS payment reconciliation gateway.

### 9.1 Data Collected During Regional Payment
- Inbound carrier SMS notifications forwarded from our dedicated gateway device are stored in PostgreSQL table `public.bd_sms_payments` ([0002_bd_sms_payments.sql](file:///o:/github/promptVault-MAX/promptVault-engine/supabase/migrations/0002_bd_sms_payments.sql)).
- Stored fields: transaction ID (`trx_id`), deposited amount (`amount_bdt`), sender phone number (`sender_msisdn`), carrier sender header (`sms_sender_id`), SIM slot (`sim_slot`), received timestamp (`sms_received_at`), and claim metadata (`claimed_by` IP, `claimed_plan_id`, and SHA-256 hashed `fulfillment_ref` formatted as `sha256:<hex>`).
- When claiming a payment, the customer optionally provides an email address purely for immediate license receipt delivery via the Resend API; customer emails and raw issued license keys are not persisted in `public.bd_sms_payments`.

### 9.2 Strict Access Isolation
- The `bd_sms_payments` table is protected by PostgreSQL Row-Level Security with all permissions revoked from `anon`, `authenticated`, and `public` roles. Access is granted exclusively to the backend `service_role`.
- Sender phone numbers are used solely for anti-fraud payment reconciliation. Phone numbers are **never** shared with third parties, sold, or used for marketing or SMS campaigns.

---

## 10. Optional Cloud Synchronization (Supabase)

PromptVault provides optional multi-device synchronization powered by Supabase.

### 10.1 Strictly Opt-In
Cloud synchronization is completely disabled by default. PromptVault requires no account or registration to use locally.

### 10.2 Encryption in Transit and Access Control
- All sync network traffic travels over secure TLS 1.3 (HTTPS).
- Storage access is strictly controlled at the PostgreSQL database layer via Row-Level Security (RLS) policies (`auth.uid() = user_id`). No other authenticated user can read or write your vault records.

### 10.3 Zero-Knowledge Payload Security
- When local vault encryption is enabled, cloud sync automatically sends only client-encrypted **AES-256-GCM** vault envelopes. When local vault encryption is off, Encrypted Cloud Sync is optional: you can enable it with a separate cloud-sync passphrase and one-time recovery key, or use standard cloud sync.
- When Encrypted Cloud Sync is enabled, the sync passphrase, recovery key, and active sync key are never sent to Supabase. The active key remains in memory only, so each device and each new browser session must unlock cloud sync again.
- The database schema (`0004_cloud_sync_envelopes.sql` and `0007_allow_optional_encrypted_cloud_vaults.sql`) accepts encrypted vault envelopes (`EncryptedVault` or `CloudSyncEnvelope`) as well as valid standard `VaultData` payloads when optional Encrypted Cloud Sync is turned off. Existing encrypted cloud copies are never silently overwritten; disabling Encrypted Cloud Sync requires unlocking first and explicit confirmation.
- Losing both the cloud-sync passphrase and recovery key makes that encrypted cloud copy unrecoverable. Supabase account recovery cannot restore the encryption key.
- Local storage follows the user's separate local-vault encryption setting. If that setting is removed while an encrypted cloud copy exists, cloud sync pauses until you unlock it or explicitly switch back to standard cloud sync.

---

## 11. Local Storage and Memory Hygiene

PromptVault operates as an offline-first Progressive Web App (PWA):

1. **Storage at Rest**: Data is stored locally in your browser `localStorage` under `prompt-vault-data`. When encryption is enabled, all prompt records, category definitions, and metadata are encrypted with AES-256-GCM.
2. **Session Memory Hygiene**: Cryptographic byte buffers in [crypto.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/utils/crypto.ts) are explicitly zero-filled (`fill(0)`) in `finally` blocks after key wrapping, unwrapping, and payload encryption/decryption. When you lock the vault or end a session ([useVault.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/hooks/useVault.ts)), `keyRef.current` is cleared to `null`, `clearSessionKey()` deletes the ephemeral transfer key from `chrome.storage.session`, and decrypted prompts in React state and `dataRef.current` are replaced with the empty `INITIAL_DATA` structure.
3. **Data Retention and Deletion**: Deleting a prompt in PromptVault marks a soft tombstone timestamp (`deletedAt`) reconciled via 30-day retention (`TOMBSTONE_RETENTION_MS` in [merge.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/utils/merge.ts)), after which expired tombstones are purged during sync sweeps. Exporting your vault via `exportVault()` produces a portable JSON file (`withoutSecrets`) under your direct local control.

---

## 12. Open-Source Transparency and Code Verification

PromptVault is licensed under the **Apache License, Version 2.0**. Our complete codebase is open and publicly verifiable:

- Inspect the application frontend entry: [App.tsx](file:///o:/github/promptVault-MAX/promptVault-engine/src/App.tsx)
- Inspect cryptographic implementation: [crypto.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/utils/crypto.ts)
- Inspect memory hygiene and storage routines: [useVault.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/hooks/useVault.ts)
- Inspect analytics initialization: [gtag-init.js](file:///o:/github/promptVault-MAX/promptVault-engine/public/gtag-init.js)
- Inspect browser extension content isolation: [content.tsx](file:///o:/github/promptVault-MAX/promptVault-engine/src/extension/content.tsx)
- Inspect session key access enforcement: [sessionBridge.ts](file:///o:/github/promptVault-MAX/promptVault-engine/src/extension/sessionBridge.ts)
- Inspect zero-knowledge notification routes: [notifications.ts](file:///o:/github/promptVault-MAX/promptVault-engine/server/routes/notifications.ts)
- Inspect smart contract provenance: [PromptProvenance.sol](file:///o:/github/promptVault-MAX/promptVault-engine/contracts/PromptProvenance.sol)
- Inspect Bangladesh SMS payment ledger: [0002_bd_sms_payments.sql](file:///o:/github/promptVault-MAX/promptVault-engine/supabase/migrations/0002_bd_sms_payments.sql)
- Inspect license device registry: [0003_license_activations.sql](file:///o:/github/promptVault-MAX/promptVault-engine/supabase/migrations/0003_license_activations.sql)
- Inspect security policy and vulnerability reporting: [SECURITY.md](file:///o:/github/promptVault-MAX/promptVault-engine/.github/SECURITY.md)

You are free to audit, test, build, and run PromptVault locally in a completely isolated offline environment.

---

## 13. Contact and Security Inquiries

If you have questions about this Privacy Policy, our data handling practices, or wish to report a security concern, please reach out:

- **Maintainer**: Sagar Biswas (@SagarBiswas-MultiHAT)
- **Email**: `sagarbiswas@multihat.dev`
- **Security Reporting**: Review our [SECURITY.md](file:///o:/github/promptVault-MAX/promptVault-engine/.github/SECURITY.md) guide or submit a private security advisory on GitHub.
- **GitHub Discussions**: [PromptVault Discussions](https://github.com/SagarBiswas-MultiHAT/promptVault/discussions)
