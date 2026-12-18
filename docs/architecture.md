# Reaper architecture and data model

Dec 18, 2026 · Living copy: [Claude Doc](https://claude.ai/artifact/Bb52WDhckPQh55DCBaLpc9)

## Summary

Reaper is a self-hosted web app with a Python backend, PostgreSQL as the single source of truth, and background workers for media analysis and collection. Every fact lives inside an investigation, carries its source, and can be traced back to the evidence that produced it. Face matches are only ever suggestions an analyst confirms.

**Goals**

- Open an investigation and build person and company dossiers inside it, with notes, files, links, screenshots and relationships.
- Ingest photos and video once (content-hash dedupe), extract location, detect faces, and suggest which known person each face is.
- Link people who appear together, and companies to the people around them.
- Optional automatic collection from public sources through plugins.
- Run as one person on a laptop today, and as a team on a shared server later, from the same codebase.

**Non-goals for v1**

- No automatic identity merges: a person is never merged or linked by a face match alone.
- No hosted multi-tenant SaaS. Each deployment is one organization.
- No bundled scrapers for sites whose terms forbid it; collectors ship for public APIs and records first.

## Recommended stack

Python on the backend, because the media and ML tooling (face detection, embeddings, OCR, EXIF, video decoding) lives there, and one language for API, workers and plugins keeps contributions simple. One `docker compose up` runs everything on a Mac or a server.

| Layer | Choice | Why |
| --- | --- | --- |
| API | FastAPI (Python 3.12+), SQLAlchemy 2, Alembic, Pydantic | Typed, async, OpenAPI out of the box for the web app and future clients |
| Database | PostgreSQL 16+ with `pgvector`, `pg_trgm`, `pgcrypto`, PostGIS | Relational core, face-embedding search, fuzzy name search, geo queries in one store |
| Graph view | Recursive SQL over a `relationship` table | Avoids a second database; Neo4j can be added later as a read replica if graphs get huge |
| Search | Postgres full-text first; OpenSearch optional later | Fewer moving parts for a solo install |
| Object storage | S3-compatible: MinIO locally, any S3 in teams | Originals, derivatives, keyframes; content-addressed by hash |
| Job queue | Redis + Dramatiq (or Celery) | Media analysis and collectors run off the request path |
| Media | ExifTool, Pillow, ffmpeg/ffprobe, PySceneDetect, imagehash | Metadata, frames, perceptual hashes |
| Faces | Pluggable backend: dlib ResNet model by default, InsightFace optional | See licensing note below |
| Web app | React + TypeScript + Vite, TanStack Query, Cytoscape.js (graph), MapLibre (map) | Investigation board, relationship graph, location map |
| Auth | Passkeys (WebAuthn) as the main sign-in, password (Argon2id) + TOTP as fallback; OIDC for teams | Solo works offline; teams plug into their identity provider |
| License | Apache-2.0 | Permissive and easy for teams and companies to adopt. GPL tools such as Blackbird run as separate processes and are never imported |

**Face model licensing matters for an open source release.** InsightFace’s code is MIT, but its pretrained models are for non-commercial research only, and its `buffalo_l` pack needs a license by email ([InsightFace README](https://github.com/deepinsight/insightface)). dlib’s face detector and recognition models are released into the public domain ([dlib-models](https://github.com/davisking/dlib-models)). So Reaper ships with dlib as the default and lets an operator switch in InsightFace or another model they have rights to, through a `FaceBackend` interface. Embeddings from different models are never compared with each other.

## System architecture

Five containers make up a deployment: web app, API, Redis, workers, and storage (Postgres plus an S3-compatible store). The browser talks only to the API; slow work such as media analysis and collection runs on workers that pick jobs from Redis.

```mermaid
flowchart TB
  web["Web app<br/>React + TypeScript"] -->|HTTPS| api["API service<br/>FastAPI: auth, roles, case checks, audit"]
  api -->|queues jobs| q["Job queue<br/>Redis + Dramatiq"]
  q --> media["Media worker<br/>hash, EXIF, OCR, keyframes, faces"]
  q --> coll["Collector runner<br/>sandboxed plugins"]
  coll -->|fetch| pub["Public sources"]
  subgraph store["Data at rest, encrypted"]
    pg["PostgreSQL<br/>pgvector, PostGIS, RLS"]
    obj["Object storage<br/>MinIO / S3 by SHA-256"]
    kms["Key store<br/>passphrase, Keychain or KMS"]
  end
  api -->|SQL, files| store
  media --> store
  coll --> store
```

The API is the only path in for people, and it enforces case membership and writes the audit trail. Workers write their results straight to storage as suggestions, and collectors reach the internet only through an allow-list.

- **Solo mode.** `docker compose up` on a Mac runs all of it, with the key store unlocked by a passphrase or the macOS Keychain at startup.
- **Team mode.** The same images on your Proxmox server (a Linux VM running Docker Compose), or Kubernetes later, with managed Postgres, S3, a KMS or Vault, OIDC login, and more worker replicas (GPU optional for faster face analysis).
- **Backups.** Nightly `pg_dump` plus object storage versioning, both encrypted; erasure keeps working on backups through key destruction.

## Data model

People and companies are shared entities that investigations reference, and every fact about them is a separate, sourced claim. That lets the same person appear in two cases without duplicate records, while each claim still says which evidence and which investigation it came from.

**Conventions for every table:** UUIDv7 primary keys (sortable by time), `created_at`, `created_by`, `updated_at`. Facts carry `status` (suggested, confirmed, rejected), `confidence` (0 to 1) and `source_evidence_id`. Anything a machine proposes starts as `suggested`.

### Investigations and access

| Table | Purpose | Key fields |
| --- | --- | --- |
| `investigation` | One case | `title`, `case_ref`, `purpose` (required), `legal_basis`, `status` (open, paused, closed), `retention_until`, `classification` |
| `investigation_member` | Who can see a case | `investigation_id`, `user_id`, `role` (owner, editor, viewer) |
| `investigation_entity` | Which people and companies are in a case | `investigation_id`, `entity_id`, `role_in_case` (subject, associate, witness, other) |
| `user` / `team` | Accounts | `email`, `password_hash` (Argon2id), `totp_secret_enc`, `is_admin`, `oidc_subject` |

**Passkeys** live in `webauthn_credential`: `user_id`, `credential_id` (unique), `public_key`, `sign_count`, `transports`, `aaguid` (authenticator model), `backup_eligible`, `backed_up` (synced passkey), `nickname`, `created_at`, `last_used_at`. A user can hold several. Only public keys are stored, so a database leak gives an attacker nothing to sign in with.

### People and companies

| Table | Purpose | Key fields |
| --- | --- | --- |
| `entity` | Supertype for anything you profile | `kind` (person, company), `display_name`, `status` (active, merged, erased), `merged_into_id` |
| `person` | Person specifics | `entity_id`, `primary_name`, `photo_face_id` (chosen profile face) |
| `company` | Company specifics | `entity_id`, `legal_name`, `jurisdiction`, `registration_no`, `status`, `website` |
| `attribute` | Every dossier fact, one row each | `entity_id`, `investigation_id`, `type`, `value_enc`, `value_blind_idx`, `value_masked`, `sensitivity`, `valid_from`, `valid_to`, `source_evidence_id`, `status`, `confidence` |
| `relationship` | Any edge between two entities | `from_entity_id`, `to_entity_id`, `type`, `directed`, `start_date`, `end_date`, `status`, `confidence`, `investigation_id` |
| `relationship_evidence` | Why an edge exists | `relationship_id`, `evidence_id`, `note` |

**Dossier fields live in `attribute`, not in columns.** Attribute types are a registry (name, alias, date of birth, email, phone, address, username and platform, government ID, vehicle, employer, education, bank or crypto account, physical description, and custom types per deployment). Each type declares its validator, its display mask and its sensitivity: normal, sensitive (contact details, IDs, addresses) or special category (health, religion, biometrics). Values are encrypted; `value_blind_idx` is a keyed HMAC of the normalised value so exact lookups like “who else has this phone number” work without decrypting.

**Relationship types** cover people and companies: family, partner, associate, knows, co-appears (from media), employee of, officer or director of, shareholder of, owns, subsidiary of, shares address with. Types are a registry too, so a team can add its own.

### Evidence

| Table | Purpose | Key fields |
| --- | --- | --- |
| `evidence` | Supertype for anything captured | `investigation_id`, `kind` (note, file, link, screenshot, media), `title`, `captured_at`, `captured_by`, `source_url`, `collector_run_id`, `blob_sha256` |
| `note` | Analyst writing | `evidence_id`, `body_md_enc` |
| `web_capture` | A link or screenshot | `evidence_id`, `url`, `final_url`, `http_status`, `html_blob_sha256`, `png_blob_sha256`, `archived_at` |
| `evidence_entity` | Evidence tagged to people or companies | `evidence_id`, `entity_id`, `mention_type` |
| `blob` | One stored file, content-addressed | `sha256` (primary key), `size`, `mime`, `storage_key`, `dek_wrapped`, `first_seen_at` |
| `custody_event` | Chain of custody for each evidence item | `evidence_id`, `action`, `actor`, `at`, `hash_before`, `hash_after` |

The same file dropped into two investigations is stored once as a `blob` and referenced by two `evidence` rows, so dedupe never leaks one case’s notes into another.

### Media and faces

| Table | Purpose | Key fields |
| --- | --- | --- |
| `media_asset` | A photo or video | `evidence_id`, `blob_sha256`, `kind` (image, video), `width`, `height`, `duration_ms`, `taken_at`, `device_make`, `device_model`, `phash`, `processing_state` |
| `media_frame` | Sampled video keyframe | `media_asset_id`, `t_ms`, `blob_sha256`, `phash`, `reason` (scene cut, interval) |
| `location` | A place tied to media or an attribute | `point` (PostGIS geography), `accuracy_m`, `source` (exif, ocr, landmark, manual), `label`, `media_asset_id`, `status` |
| `face` | One detected face | `media_asset_id`, `media_frame_id`, `bbox`, `quality`, `crop_blob_sha256`, `track_id`, `detector` |
| `face_embedding` | Vector for matching | `face_id`, `model` (name and version), `vector` (pgvector), `investigation_id` |
| `face_track` | Same face across video frames | `media_asset_id`, `best_face_id`, `first_t_ms`, `last_t_ms` |
| `face_identity` | Confirmed face to person | `face_id`, `entity_id`, `confirmed_by`, `confirmed_at` |
| `face_match_suggestion` | Proposed face to person | `face_id`, `candidate_entity_id`, `distance`, `model`, `status`, `decided_by`, `decided_at` |
| `co_occurrence` | Two people in one asset | `media_asset_id`, `entity_a`, `entity_b`, `frame_ids` |

### Collection and system

| Table | Purpose | Key fields |
| --- | --- | --- |
| `collector` | Installed plugin | `name`, `version`, `enabled`, `config_enc`, `capabilities` |
| `collector_run` | One execution | `collector_id`, `investigation_id`, `input`, `started_by`, `status`, `started_at`, `finished_at`, `stats` |
| `audit_event` | Append-only log | `at`, `actor_id`, `action`, `object_type`, `object_id`, `investigation_id`, `ip`, `detail`, `prev_hash`, `hash` |
| `erasure_record` | Proof a person was erased | `subject_ref_hash`, `requested_by`, `reason`, `executed_at`, `counts` |

## Photo and video pipeline

Photos and video share one pipeline; video adds a keyframe step in front of face detection. Each stage is a queued job that records its own state on `media_asset.processing_state`, so a failed stage can be retried without redoing the rest.

```mermaid
flowchart LR
  ingest["Ingest"] --> dedupe["Dedupe<br/>SHA-256 + pHash"] --> meta["Metadata<br/>EXIF, GPS, OCR"] --> kf["Keyframes<br/>video only"] --> detect["Detect faces"] --> embed["Embed and search"] --> m{"Close match?"}
  m -->|yes| sug["Suggestion<br/>analyst confirms"] -->|confirmed| link["Link people<br/>co-appears, seen at"]
  m -->|no| unk["Unknown group<br/>analyst names it"] --> link
```

Every path to a link passes through an analyst: a close match becomes a suggestion, and an unknown face waits in a group until someone names it.

**There is no exact “person hash”.** Two photos of the same face never produce the same bytes, so a cryptographic hash cannot identify a person. Instead each face becomes an embedding (a vector of 128 to 512 numbers depending on the model), and “is this person already in Reaper” becomes a nearest-neighbour search over confirmed faces. pgvector’s HNSW index makes that fast enough for millions of faces on one Postgres.

1. **Ingest and dedupe.** The upload streams to object storage while a SHA-256 is computed. If that hash already exists as a `blob`, Reaper stores nothing new, creates the `evidence` row, and tells you the file is already known (naming only investigations you can see). A perceptual hash (pHash) also flags near-duplicates such as resized or re-compressed copies, as a suggestion rather than a rejection. The original is never modified; all work happens on derivatives.
2. **Metadata.** ExifTool reads capture time, device make and model, orientation and GPS from images, and ffprobe reads creation time and embedded GPS from video containers. The raw metadata is kept, encrypted, as evidence. Many platforms strip EXIF on upload, so an empty result is normal.
3. **Visual location.** OCR (Tesseract or PaddleOCR) pulls text such as street signs, shop names and plates, and stores it as searchable text plus place hints. Landmark or scene geolocation is a plugin slot, not a built-in, because its accuracy varies widely. Every location records its `source`, and anything not from GPS is a suggestion until confirmed.
4. **Video keyframes.** PySceneDetect finds scene cuts, and ffmpeg also samples at a fixed interval (configurable), capped per video. Near-identical frames are dropped by pHash. Faces in consecutive frames are joined into a `face_track` by box overlap and embedding similarity, so one person on screen for a minute becomes one track, matched once using its sharpest face.
5. **Face detection and quality.** The active `FaceBackend` finds faces, crops them, and scores quality (size, blur, pose). Faces below the quality threshold are kept for viewing but never used for matching, which cuts false matches sharply.
6. **Embedding and search.** Each usable face is embedded and searched against confirmed faces of the same model. By default the search covers only the current investigation; widening it to every investigation you can access is a deliberate toggle that is written to the audit log.
7. **Suggestions.** The closest candidates under a distance threshold become `face_match_suggestion` rows in a review queue, shown side by side with the existing person’s best faces. Nothing is linked until an analyst confirms.
8. **Unknown faces.** Faces with no candidate are clustered with each other, so the same stranger across ten photos shows up as one “unidentified” group. One click creates a new person from a group and confirms all its faces at once.
9. **Links after confirmation.** When two or more confirmed people appear in the same asset, Reaper writes a `co_occurrence` row and adds or strengthens a `co-appears` relationship whose evidence is the asset. If the asset has a location and time, each person gets a “seen at” entry for the map and timeline.

**Model changes.** Every embedding stores its model name and version. Switching backends queues a re-embed of confirmed faces; until it finishes, matching uses the old vectors.

**Video limits.** Maximum video length is a setting in the admin area, defaulting to 5 minutes, alongside the sampling interval and frame cap. Longer uploads are refused with a message naming the limit, or, if an admin allows it, trimmed to the limit. When the media worker starts it runs a short benchmark (detect and embed a fixed set of sample frames) and records frames per second for its hardware. The admin page then shows a recommended maximum: the length whose sampled frames finish within a target time (default 10 minutes), worked out as

```latex
\text{recommended minutes} = \frac{\text{benchmark frames per second} \times \text{target seconds}}{\text{frames sampled per second of video} \times 60}
```

The page also notes when a GPU was detected, and that adding worker replicas raises throughput roughly in proportion.

## Collector plugins

A collector is a Python package that takes a typed input (a name, email, domain, username, company number, image) and returns typed findings. Collectors never write to the database: Reaper turns their findings into suggested attributes, relationships and evidence that an analyst accepts or rejects.

```python
class Collector(Protocol):
    meta: CollectorMeta          # name, version, author, license, homepage
    accepts: set[InputType]      # e.g. {EMAIL, USERNAME}
    produces: set[FindingType]   # e.g. {ATTRIBUTE, LINK, ENTITY, MEDIA}
    config_schema: type[BaseModel]   # API keys etc., stored encrypted
    rate_limit: RateLimit        # requests per window, enforced by the runner
    network: list[str]           # hosts it may contact, enforced by the runner

    async def run(self, inp: Input, ctx: RunContext) -> AsyncIterator[Finding]: ...
```

- **Discovery.** Plugins register through Python entry points (`reaper.collectors`), so `pip install reaper-collector-x` is enough to install one.
- **Findings.** Each `Finding` carries its value, a source URL, retrieval time and the raw response; the raw response is stored as evidence so every suggestion is traceable.
- **Isolation.** The runner executes each run in a worker with only the hosts in `network` allowed, a timeout, and no database credentials.
- **Scheduling.** Runs are manual by default; an investigation can opt in to re-running a collector on a schedule to watch for changes, and the diff is shown as new suggestions.
- **Media handoff.** Media a collector returns enters the normal photo and video pipeline, so dedupe and face suggestions apply.
- **First-party set.** Ship a few low-risk collectors to prove the interface: DNS and WHOIS, certificate transparency, company registries with public APIs (for example UK Companies House, OpenCorporates), Wayback Machine snapshots, and a web page capture tool. Each collector’s README states the terms of the source it uses.

### Blackbird collector

[Blackbird](https://github.com/antoniaci/blackbird) searches for accounts by username or email across 600+ sites using the WhatsMyName site list, and can pull profile metadata (name, avatar, bio) from some of them. Reaper ships a `reaper-collector-blackbird` plugin for it.

- **Licensing.** Blackbird is GPL-3.0 and Reaper is Apache-2.0, so the plugin never imports Blackbird code or bundles it. It runs your separately installed Blackbird as a subprocess and reads its JSON output. The admin sets the Blackbird path, and its Python environment, in the plugin config.
- **Inputs.** `USERNAME` and `EMAIL` attributes, one or many. An option passes `--permute` for name variations.
- **Call.** `python blackbird.py --username <u> --json --no-nsfw --timeout <t>` (or `--email`), with Blackbird’s own `--proxy` set from Reaper’s proxy setting. Its AI profiling (`--ai`) stays off, because it sends results to a third-party service.
- **Mapping.** Each `FOUND` result becomes a suggested `username` attribute (site, URL, category) with the raw JSON stored as evidence. Extracted metadata becomes suggested attributes (name, location, bio), and avatar URLs are fetched into the photo pipeline so faces can be matched.
- **Noise control.** Site checks can give false positives, so findings group by category in the review queue, and an analyst can accept a whole category or only single sites.

## Security

The investigation is the security boundary: you see a person, file, face or fact only through an investigation you are a member of. That rule is enforced twice, in the API and in Postgres row-level security, so a bug in one layer does not expose data.

### Access control

| Role | Scope | Can |
| --- | --- | --- |
| Admin | Deployment | Manage users, plugins, keys and retention; cannot read case data unless also a member |
| Owner | Investigation | Everything in the case, add members, export, close, erase |
| Editor | Investigation | Add and edit evidence, confirm or reject suggestions, run collectors |
| Viewer | Investigation | Read only; sensitive attributes stay masked until revealed |

- Revealing a sensitive or special-category value is a deliberate click that is audited.
- Cross-investigation face search and entity lookup return only results from cases the user belongs to.
- Solo mode is the same model with one owner, so nothing changes when a team arrives.

### Sign-in and passkeys

Passkeys are the recommended sign-in: phishing-resistant, nothing to steal from the server, and they count as two factors on their own. The backend uses the [`webauthn`](https://pypi.org/project/webauthn) Python library (BSD-3-Clause, 3.0.1 released Sep 2026), and the web app uses SimpleWebAuthn’s browser helpers.

- **Methods.** Passkey alone, or password plus TOTP. Teams can add OIDC; passkeys still work for break-glass admin accounts.
- **Admin policy.** Allow passkeys (default on), require passkeys for admins, require passkeys for everyone, and whether synced passkeys (iCloud Keychain, Google Password Manager, 1Password) are allowed or only device-bound security keys such as YubiKeys.
- **Enrolment.** Offered right after first sign-in; each user manages their passkeys under Account, with nicknames and last-used times. Removing the last sign-in method is blocked.
- **Recovery.** One-time recovery codes at enrolment, plus an admin-issued, single-use reset link that expires in 24 hours. Every reset is audited.
- **Hosting.** WebAuthn only works over HTTPS (or `localhost`), and passkeys are bound to the hostname. Solo installs use `localhost`; the Proxmox team install needs a fixed hostname with a TLS certificate (for example Caddy with an internal CA or Let’s Encrypt), and changing that hostname later means re-enrolling passkeys.
- **Re-authentication.** Revealing special-category data, exporting a dossier and erasing a person ask for a fresh passkey or TOTP check.

### Encryption at rest

Envelope encryption: a key-encryption key (KEK) wraps per-investigation and per-person data keys (DEKs), and each blob gets its own DEK.

- **KEK source.** A passphrase-derived key (Argon2id) for solo installs, the macOS Keychain when available, or a KMS or Vault for teams. The KEK never sits in the database.
- **Field level.** Attribute values, notes, raw EXIF, collector configs and TOTP secrets are encrypted with AES-256-GCM by the app before they reach Postgres.
- **Files.** Blobs are encrypted before upload to object storage; the wrapped DEK sits on the `blob` row.
- **Embeddings.** Face vectors must stay searchable, so they rely on disk-level encryption (FileVault, LUKS or cloud volume encryption), which the install guide makes a requirement.
- **Crypto-shredding.** Destroying a DEK makes every copy of its data unreadable, including copies in old backups.

### Audit log

Every read of a dossier, reveal, export, face search, confirmation, collector run, login and erasure writes an `audit_event`. Each row stores the hash of the previous row, so editing or deleting history breaks the chain and is detected by a nightly check. Owners can view their case’s log; admins can view login and system events.

### Other basics

Passkeys or TOTP on every account, sessions bound to secure HTTP-only cookies, CSRF protection, a strict Content Security Policy, uploads parsed only in workers, and a dependency and container scan in CI.

## Privacy, retention and erasure

Face recognition is the legally riskiest part of Reaper, so it is off by default and is switched on per investigation with a recorded purpose and legal basis. Illinois BIPA requires a public retention policy, destruction once the purpose is met or within 3 years of the person’s last interaction, and a written release from the person before biometrics are collected ([740 ILCS 14/15](https://ilga.gov/legislation/ilcs/documents/074000140K15.htm)). GDPR treats biometrics used to identify someone as special-category data under Article 9 and gives people a right to erasure under Article 17. Reaper cannot make an operator compliant, but it can make the compliant path the easy one.

### Built-in controls

- **Face recognition switch.** Deployment-wide off by default. When enabled, each investigation must record a purpose and legal basis before face embedding runs in it. Detection without embedding (boxes for viewing and blurring) stays available.
- **Bystander protection.** Faces never confirmed to a person are embedded only for clustering inside their investigation, and are purged on a schedule (default: when the case closes). Faces can be blurred on export.
- **Retention.** Each investigation has `retention_until`; a daily job warns owners 30 days ahead, then erases or archives per policy. Confirmed face embeddings follow the person’s retention, not the photo’s.
- **Minimisation.** Collectors fetch only what their input asks for, and raw responses inherit the investigation’s retention.
- **Policy template.** The repo ships a sample biometric retention policy and a data protection impact assessment template operators can adapt.

### Erasing one person

An owner, or an admin acting on a subject request, can erase a person across every investigation:

1. Delete `face_embedding`, `face_identity`, `face_match_suggestion` and face crops for that person, then remove them from any cluster.
2. Delete their `attribute`, `relationship`, `co_occurrence` and `evidence_entity` rows. Attribute values are also encrypted under a per-person data key, which is destroyed, so copies in backups become unreadable.
3. For each evidence item tagged only to that person, delete it and its blob if no other evidence references the blob. Items that also concern others are kept, with the person’s faces blurred in derivatives.
4. Mark the `entity` as `erased`, keep only an `erasure_record` with a salted hash of the subject reference and row counts, and write the audit event. The hash lets Reaper warn if the same subject is re-added later without storing who they were.
5. Return a receipt the operator can send to the requester.

Export for access requests uses the same traversal in read mode and produces a zip of everything held about the person.

## Decisions

| Topic | Decision (2026-12-18) |
| --- | --- |
| Unknown faces | Grouped into unidentified clusters; a person is created with one click. Revisit later if needed |
| License | Apache-2.0 |
| Team hosting | Proxmox server, set up when a team needs it |
| First collectors | DNS and WHOIS, certificate transparency, company registries, Wayback Machine, web capture, and Blackbird |
| Video limits | Admin setting, 5 minute default, with a hardware-based recommendation |

## Next steps

Step 2 builds the core app: repository and CI, the schema above as Alembic migrations, auth and investigation membership, person and company profiles with attributes, evidence upload with hash dedupe, relationships and the graph view, search, and the audit log. The face pipeline (step 3) and collectors (step 4) build on that.
