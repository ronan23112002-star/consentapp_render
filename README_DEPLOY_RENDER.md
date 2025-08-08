# ConsentApp – Déploiement gratuit (Render API + Neon DB + Vercel Front)

## 0) Pré-requis
- Un repo GitHub avec ce projet.
- Comptes gratuits: **Neon**, **Render**, **Vercel**.

---
## 1) Créer la base PostgreSQL (Neon)
1. Crée un projet sur https://neon.tech → **Create project**.
2. Copie la **DATABASE_URL** (format `postgresql://...`).
3. Dans Neon, crée une **branch** et une **database** si besoin (par défaut `main`/`neondb`).

---
## 2) API sur Render (gratuit)
1. Va sur https://render.com → **New** → **Web Service** → Connecte ton **repo GitHub**.
2. **Root directory**: `.` (racine).
3. **Environment**: `Node`.
4. **Build Command**:
   ```bash
   npm ci
   npx prisma generate --schema packages/db/prisma/schema.prisma
   npm --workspace apps/api run build
   ```
5. **Start Command**:
   ```bash
   node apps/api/dist/server.js
   ```
6. **Environment Variables** du service:
   - `DATABASE_URL` = (celle de Neon)
   - `JWT_SECRET` = une longue chaîne aléatoire
7. Déploie → note l’URL publique Render (ex: `https://consentapi.onrender.com`).
8. Va dans **Shell** du service (ou **Jobs**) et applique les migrations:
   ```bash
   npx prisma migrate deploy --schema packages/db/prisma/schema.prisma
   ```

---
## 3) Front sur Vercel
1. Importe le repo dans **Vercel**.
2. Paramètres → **Root Directory**: `apps/web`
3. **Environment Variables**:
   - `NEXT_PUBLIC_API_URL` = URL publique Render (ex: `https://consentapi.onrender.com`)
4. **Deploy** → tu obtiens une URL (ex: `https://consentapp.vercel.app`).

> Remarque: un fichier `apps/web/.env.production` est fourni comme aide, mais sur Vercel il faut **définir la variable dans l’UI**.

---
## 4) Test
- Ouvre l’URL Vercel → crée un compte → crée un consentement → signe → export PDF.
- Si 404/500, regarde l’onglet **Network** du navigateur; l’URL API doit pointer vers Render.

---
## 5) Développement local (optionnel)
```bash
docker compose up -d
npm install
npx prisma generate --schema packages/db/prisma/schema.prisma
npx prisma migrate dev --schema packages/db/prisma/schema.prisma
npm --workspace apps/api run dev
npm --workspace apps/web run dev
```

Bon déploiement 🚀
