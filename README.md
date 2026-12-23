# SIVARAJ | Neural Universe V3

## Run
1. Install Node.js 20 or newer.
2. Open this folder in VS Code.
3. Run `npm install` then `npm run dev`.
4. Open the local URL displayed by Vite.

## What's included
- Complete React homepage with humanoid procedural 3D robot, mouse tracking and animated arms.
- High contrast futuristic UI, mobile navigation, opening animation.
- About, Skills, Projects, Certificates, Resume and Contact sections.
- Certificate vault React UI connected to `/api/vault` endpoints.

## Certificate security
The frontend alone does NOT secure PDFs. The vault expects a separate backend, which is not included in this ZIP. Use the previously supplied `SIVARAJ_Certificate_Vault_Starter.zip` backend, place it in a separate folder and configure `.env`, SMTP, password hash and private PDFs. The Vite proxy is configured for a backend running on port 3001. Do not place private certificates in `public/`. The backend starter is a development example and needs a persistent database, email verification and security hardening before public deployment. The email address and actual certificates have not been configured.

## Personalise
Edit `src/App.jsx` to add your real projects, social links and resume. Replace placeholder text only after you have your information ready. Robot is built from geometry, no external GLB model needed.
