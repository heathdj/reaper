# Reaper roadmap

Reaper is an open source (Apache-2.0) investigation platform for people and companies: open an investigation, build dossiers with notes, files, links, screenshots and relationships, ingest photos and video with face-match suggestions, and optionally collect from public sources.

## Steps

1. **Architecture and data model** (done, 2026-12-18): [architecture.md](architecture.md)
2. **Core app**: repository scaffolding and CI, schema as Alembic migrations, auth and investigation membership, person and company profiles with attributes, evidence upload with hash dedupe, relationships and graph view, search, audit log.
3. **Photo and video pipeline**: SHA-256 and pHash dedupe, EXIF/GPS and OCR location hints, keyframe sampling, face detection and embeddings, confirm-only match suggestions, unidentified groups, co-occurrence links.
4. **Collectors**: plugin interface, then DNS and WHOIS, certificate transparency, company registries, Wayback Machine, web capture and Blackbird.

Access control, encryption at rest, the audit log and per-person erasure (BIPA/GDPR) are built in from step 2, not added later.

## Decisions (2026-12-18)

| Topic | Decision |
| --- | --- |
| Platform | Self-hosted web app + Python backend; Docker Compose on a Mac for solo use |
| License | Apache-2.0 |
| Team hosting | Proxmox server (Linux VM running Docker Compose), set up when a team needs it |
| Unknown faces | Grouped into unidentified clusters; a person is created with one click. May revisit |
| First collectors | DNS and WHOIS, certificate transparency, company registries, Wayback Machine, web capture, Blackbird |
| Blackbird | GPL-3.0, so it runs as a separate, separately installed process; Reaper never imports or bundles it |
| Video limits | Admin setting, 5 minute default, with a recommendation from a worker hardware benchmark |
| Sign-in | Passkeys (WebAuthn) recommended; password + TOTP fallback; OIDC optional for teams. Team install needs a fixed HTTPS hostname |
| Face model | dlib (public domain models) by default; InsightFace or others optional where the operator holds rights |

## Mockup

[docs/mockup/index.html](mockup/index.html) is a clickable front-end mock-up (open it in a browser). It covers the passkey sign-in screen, the case overview, person dossier, face review queue, media ingest, collectors (including Blackbird) and admin settings (including passkey policy). All data in it is fictional sample data.
