# Congruency

A dashboard for drafting, signing and tracking contracts, built for the DocuSign Unlocked Hackathon (2025).

I built it after running into the same problem as a freelance developer: contracts took too long to agree on, and deadlines slipped once the work started. Congruency drafts contracts from templates with AI, sends them for signature through the DocuSign API, and tracks milestones with reminders.

## Built with

- Next.js frontend (`frontend/`)
- Flask API (`backend/`, `flask/`)
- Supabase for PostgreSQL and file storage
- DocuSign eSignature API

## DocuSign key

The DocuSign scripts in `frontend/app/protected/docusign/` read an RSA private key from a local `private.key` file. Generate your own key pair for your DocuSign integration and save it there. Key files are gitignored, so never commit one. Set `DOCUSIGN_INTEGRATION_KEY` and `DOCUSIGN_USER_ID` in `frontend/.env.local` (see `frontend/.env.example`). Plain Node doesn't load that file, so run the scripts from `frontend/` with `node --env-file=.env.local app/protected/docusign/testing.js` (Node 20.6+).

[Devpost](https://devpost.com/software/congruency) · [Demo video](https://www.youtube.com/watch?v=DhgdXfpTxos)
