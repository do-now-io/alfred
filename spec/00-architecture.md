# spec/00 — Architecture

> **Cible v1 : application desktop cross-platform (Windows + macOS)** construite
> avec **Tauri v2**, + un **backend Alfred** (proxy IA + metrics). Voir
> `spec/README.md` pour le périmètre et le statut.

## Vue d'ensemble

Le backend desktop est en **Rust**, le frontend est une WebView affichant du
**React 18 + TypeScript**. Partage des responsabilités, strict :

| Couche | Responsabilité |
|---|---|
| Rust (backend desktop) | OS + réseau : audio, fichiers/vault, SQLite, secrets, HTTP sortant (Claude ou proxy AlfredIA) |
| Frontend (WebView) | Affichage + état d'UI uniquement — aucune logique métier, aucun secret, aucun appel API externe |
| Backend Alfred (serveur) | Proxy Claude (AlfredIA) + collecte des metrics (repo privé `alfred-backend`) |

Le frontend dérive ses **données** du backend (via `invoke` + événements) et
garde un **état d'UI** local (navigation, sélection) via Zustand + react-router.

## Plateformes supportées (v1)

| OS | Version min | WebView | Notes |
|---|---|---|---|
| Windows | 10 (1809+) et 11 | **WebView2** | Préinstallé sur Win 11 |
| macOS | 13 (Ventura) et + | **WebKit** | ≥ 13 couvre ScreenCaptureKit (audio système) |

Identifiant : **`com.alfred.app`**.

## Stack technique

- **Rust** (edition 2021) + **Tokio** ; **Tauri v2** (plugins `shell`, `opener`, `dialog`)
- **React 18** + **TypeScript 5**, **Zustand**, **react-router-dom**, **Tailwind v4**
- **CodeMirror 6** + **react-markdown/remark-gfm** (notes), **react-force-graph-2d** (graphe)
- **SQLite** via `sqlx` — **config / état local uniquement**
- **whisper-rs** (transcription locale, spec/04) · **reqwest** (HTTP sortant)

## Accès IA — deux modes

- **Clé perso** : l'app appelle `https://api.anthropic.com/v1/messages` avec la clé de l'utilisateur (`secrets.json`).
- **AlfredIA** : l'app appelle **notre proxy** avec un token AlfredIA ; le proxy détient la vraie clé Anthropic. Corps de requête identique → seuls **l'URL de base + l'en-tête d'auth** changent (voir spec/05 ; le proxy vit dans le repo privé `alfred-backend`).

## Modèle de processus

```
┌──────────────────── Poste utilisateur (Win / macOS) ────────────────────┐
│  ┌──────────────────┐   IPC    ┌───────────────┐                         │
│  │   Rust Backend   │◄────────►│  WebView (UI) │                         │
│  │  audio · Whisper │ invoke   │  React + TS   │                         │
│  │  vault · SQLite  │ emit     │  Zustand      │                         │
│  │  secrets.json    │          └───────────────┘                         │
│  └────────┬─────────┘                                                    │
└───────────┼──────────────────────────────────────────────────────────────┘
            │ HTTPS (clé perso → Anthropic  |  AlfredIA → proxy)
            ▼
   Anthropic API      ◄──────  Backend Alfred (proxy + metrics, repo privé alfred-backend)
```

## Convention IPC

### Commandes (frontend → backend) — snake_case, `async`

```typescript
import { invoke } from '@tauri-apps/api/core';
await invoke('start_recording', { source: 'mic_only' });
await invoke('ask_notes', { question: '…', history: [] });
```

Domaines dans `src-tauri/src/lib.rs` : enregistrement, dictée, transcription, IA
(+ ingestion + actions agentiques), todos, notes (vault), notes-chat, partage,
**e-mails** (spec/24), **calendrier Google** (spec/02), config & secrets, système.
*(Suggestions et appels Vapi ont été **supprimés** — Phase D, migration 008 ; le
calendrier a été **rouvert** post-v1, spec/02. Cette ligne décrivait encore l'état
pré-Phase D avant l'audit 2026-08.)*

### Événements (backend → frontend) — kebab-case

| Événement | Payload | v1 |
|---|---|:--:|
| `recording-status-changed` | `{ status, duration_seconds, ... }` | ✅ |
| `transcription-progress` / `-complete` / `-failed` | voir spec/04 | ✅ |
| `download-progress` | `{ percent, bytes_downloaded, total_bytes }` | ✅ |
| `ingestion_completed` / état Alfred | voir spec/05, spec/10 | ✅ |
| `todos-updated` | `{ count }` | ✅ |
| `recording-source-fallback` | `{ requested, effective }` — audio système indispo (spec/03) | ✅ |
| `clarifications-ready` · `pending-clarifications-changed` | voir spec/17 | ✅ |
| `context-status-changed` | voir spec/13 | ✅ |
| `email-sync-progress` · `pending-email-reviews-changed` | voir spec/24 | ✅ |
| `calendar-synced` | `{ event_count, synced_at }` (spec/02) | ✅ |
| ~~`suggestion-ready` · `call-*`~~ | spec/08–09 — **code supprimé** (Phase D) | ❌ |

## Stockage

`$APP_DATA_DIR` : `%APPDATA%\com.alfred.app\` (Windows) ·
`~/Library/Application Support/com.alfred.app/` (macOS).

| Contenu | Chemin |
|---|---|
| Base SQLite (config/état) | `$APP_DATA_DIR/alfred.db` |
| Secrets | `$APP_DATA_DIR/secrets.json` (0600 sur Unix) |
| WAV (temporaires) | `$APP_DATA_DIR/recordings/{id}.wav` |
| Modèles Whisper | `$APP_DATA_DIR/models/ggml-{size}.bin` |
| Vault de notes | dossier choisi par l'utilisateur (config `notes_vault_path`) |

Migrations SQLite : `src-tauri/migrations/NNN_*.sql`, appliquées au démarrage,
**additives uniquement**.

## Secrets — `secrets.json`

Fichier JSON local (module `keychain`, nom historique). Inventaire v1 :

| Compte | Contenu | Depuis |
|---|---|---|
| `claude_api_key` | Clé Anthropic (mode « clé perso ») | v1 |
| `alfredia_token` | Token AlfredIA (obtenu via Stripe + loopback, repo privé `alfred-backend`) | v1 |
| `imap_host` / `imap_port` / `imap_use_ssl` | Serveur IMAP (spec/24) | post-v1 |
| `imap_username` / **`imap_password`** | Identifiants IMAP — **mot de passe d'application en clair** (spec/24) | post-v1 |
| `google_access_token` / **`google_refresh_token`** / `google_expires_at` | OAuth Google Calendar (spec/02) | post-v1 |

> **⚠️ Compromis v1 à re-trancher (audit 2026-08).** Secrets en quasi-clair dans
> un fichier : « OK pour un petit groupe sur leurs machines » a été décidé quand
> l'inventaire tenait en **2 clés d'API révocables**. Il en contient aujourd'hui
> **8 entrées**, dont un **mot de passe de boîte mail** et un **refresh token
> Google de longue durée** — deux secrets dont la compromission ne se limite pas
> à Alfred. De plus le `chmod 0600` n'est posé que sous **Unix**
> (`#[cfg(unix)]`) : sous **Windows**, le fichier n'a aucune protection
> particulière. Chiffrement natif OS (DPAPI / Keychain) → voir ROADMAP Phase H.

## Modèle async & état

Runtime **Tokio** de Tauri. Tâches longues via `spawn` ; Whisper (C++ bloquant)
via `spawn_blocking`. État partagé dans `tauri::State<AppState>` (db, handle
d'enregistrement, `transcription_tx`, `http_client`, `vault_path`, `oauth_port`
— ce dernier réutilisé pour le loopback AlfredIA).

## Types TypeScript (`ts-rs`)

Types Rust exposés annotés `#[derive(TS)]` → régénérés par `npm run generate-types`
(test `export_bindings`). Fichiers générés dans `src/bindings/`, **committés**.

## Graphe de dépendances (v1)

```
00 Architecture → 01 Data Model
   ├─ 03 Audio → 04 Transcription → 05 AI + Ingestion
   │                                   ├─ 06 Todos (vault)
   │                                   └─ 07 Notes ─ 07b Chat (RAG) · 07c Graphe
   ├─ 10 Accueil   ├─ 11 Settings   ├─ 12 Permissions
   ├─ 13 Onboarding └─ 14 Feedback
   └─ 15 Backend AlfredIA + Metrics

Post-v1 (construits, greffés sur ce socle) : 02 Calendar · 16b Contexte projet ·
18 Partage · 21 i18n · 22 Actions agentiques · 23 Liens internes ·
24 E-mails · 27 Auto-update · 28 Projets unifiés.
Supprimés : 08 Suggestions · 09 Phone Calls · Ingest CLI (Phase D).
```

## Structure du projet

```
alfred/
├── spec/                     # specs + README (index/statut)
├── src-tauri/src/
│   ├── lib.rs                # commandes Tauri + builder
│   ├── state.rs · db/ · keychain.rs (secrets.json)
│   ├── audio/{mod,wasapi_loopback}.rs · transcription/
│   ├── ai/{mod,chat,chat_history,agent_actions,pending_clarifications}.rs
│   ├── todos/ · notes/{mod,vault,frontmatter,graph,context,project_context,
│   │                   project_overview,todo_md}.rs
│   ├── calendar.rs (spec/02) · email.rs (spec/24) · sharing.rs (spec/18)
│   ├── seed.rs · metrics.rs · subscription.rs · feedback.rs · keychain.rs
│   └── (auth/ · suggestions/ · phone_calls/ · ingest.rs : SUPPRIMÉS, Phase D)
├── src/{screens,components,store,bindings}/
├── migrations/ · capabilities/ · tauri.conf.json
└── (backend Alfred = service séparé, repo privé alfred-backend)
```

## Hors v1 / plus tard

- ~~**Calendrier + connexion Google / OAuth** : entièrement retiré~~ →
  **ROUVERT et construit** post-v1 (spec/02, Google uniquement). `calendar.rs`
  existe ; `auth/` a bien disparu (l'OAuth vit dans `calendar.rs`).
- **Suggestions** (08) et **appels Vapi** (09) : **code supprimé** (Phase D,
  migration 008) — pas « présent en attente de réactivation ».
- **Ingest CLI** : supprimé, remplacé par l'ingestion API (spec/05).
- **Chiffrement natif des secrets** (Keychain macOS / DPAPI Windows) — devenu
  plus urgent depuis que le fichier contient un mot de passe IMAP et un refresh
  token Google (voir §Secrets, ROADMAP Phase H).
- **Audio système macOS** (helper ScreenCaptureKit) — jamais écrit (spec/03).

> Cette section décrivait l'état **pré-Phase D / pré-post-v1** ; remise à jour à
> l'audit 2026-08.
