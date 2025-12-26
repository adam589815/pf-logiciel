# PermisFacile – Logiciel (Next.js + Supabase + Stripe)

Ce projet contient :
- Auth Supabase (login/register)
- Essai gratuit limité (15 minutes) via table `entitlements`
- Paiement Stripe (Checkout) + Webhook → déblocage **à vie** (`paid_at`)

## 1) Installation

```bash
npm install
```

## 2) Variables d’environnement

Copie `.env.example` en `.env.local` et complète les valeurs :

```bash
cp .env.example .env.local
```

> ⚠️ Ne commit **jamais** `.env.local` (il est ignoré par `.gitignore`).

## 3) Lancer en local

```bash
npm run dev
```

Ouvre : `http://localhost:3000`

## 4) Webhook Stripe en local (obligatoire)

Stripe doit pouvoir appeler ton webhook en local. Utilise Stripe CLI :

```bash
stripe login
stripe listen --forward-to localhost:3000/api/stripe/webhook
```

La commande affiche un `whsec_...` → colle-le dans `STRIPE_WEBHOOK_SECRET` (dans `.env.local`), puis redémarre `npm run dev`.

## 5) Mise en prod (Vercel)

1. Push sur GitHub
2. Import du repo dans Vercel
3. Ajoute les mêmes variables d’environnement dans Vercel (Settings → Environment Variables), avec :
   - `NEXT_PUBLIC_SITE_URL=https://www.permisfacile.be`
   - `STRIPE_SECRET_KEY=sk_live_...`
   - `STRIPE_PRICE_ID=price_live_...`
4. Stripe Dashboard (LIVE) → Developers → Webhooks :
   - Endpoint : `https://www.permisfacile.be/api/stripe/webhook`
   - Event : `checkout.session.completed`
   - Copie le `whsec_...` dans `STRIPE_WEBHOOK_SECRET` (Vercel)

## Notes sécurité
- Les clés Stripe/Supabase doivent rester **secrètes**
- Si une clé a été partagée par erreur, fais une rotation côté Stripe/Supabase.
