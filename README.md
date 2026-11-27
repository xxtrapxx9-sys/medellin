# CraftZone – krok 1: Tebex platby

## Proměnné na Vercelu (Project → Settings → Environment Variables)
- SITE_URL                – např. https://tvuj-web.vercel.app (bez lomítka na konci)
- TEBEX_PUBLIC_TOKEN      – Tebex → Developers → API Keys (veřejný webstore token)
- TEBEX_WEBHOOK_SECRET    – Tebex → Developers → Webhooks → Endpoints (secret)
- TEBEX_PKG_SILVER / TEBEX_PKG_GOLD / TEBEX_PKG_PLATINUM – ID balíčků z Tebexu
- Upstash Redis: přidej přes Vercel → Storage → Marketplace (proměnné se vloží samy)

## Tebex
- Webhook endpoint: https://tvuj-web.vercel.app/api/tebex-webhook  (událost payment.completed)
- U každého balíčku přidej příkaz pro server, např. LuckPerms:  lp user {username} parent set gold
