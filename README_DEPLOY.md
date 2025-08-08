# ConsentApp – Déploiement (Vercel + Railway)

## 1) Base de données (Railway)
- Crée un Postgres et récupère la `DATABASE_URL`.

## 2) API (apps/api) sur Railway
- Méthode Dockerfile (recommandée) : Dockerfile = `apps/api/Dockerfile`
- Variables d'env : `DATABASE_URL`, `JWT_SECRET`
- Après build : lancer `npx prisma migrate deploy --schema packages/db/prisma/schema.prisma`

## 3) Front (apps/web) sur Vercel
- Root Directory : `apps/web`
- Env : `NEXT_PUBLIC_API_URL=https://<ton-api>.railway.app`

## 4) Teste
- Ouvre l’URL Vercel et crée un compte.
