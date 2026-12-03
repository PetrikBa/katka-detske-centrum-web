# Detské centrum Katka

https://www.katkadetskecentrum.sk

Webová stránka detského centra Katka v Novom Meste nad Váhom. Obsahuje informácie o centre, oslavách, cenníku a podujatiach, kontaktné údaje a formulár na dopyt oslavy.

## Použité technológie

- **React** — tvorba používateľského rozhrania z opakovane použiteľných komponentov.
- **TypeScript** — typová kontrola kódu aplikácie.
- **Vite** — vývojový server a zostavenie frontendovej aplikácie.
- **Tailwind CSS** — štýlovanie stránky pomocou utility tried.
- **Lucide React** — sada ikon použitá v rozhraní.
- **PHP a PHPMailer** — plánované spracovanie a e-mailové odosielanie dopytov na serveri.
- **Cloudflare Turnstile** — ochrana formulára pred automatizovaným odosielaním.

## Požiadavky

- Node.js a npm
- PHP hosting s podporou PHPMailer pre spracovanie dopytov z formulára

## Štruktúra projektu

- `src/App.tsx` — skladá jednotlivé sekcie stránky.
- `src/components/` — formulár a obsahové komponenty, napríklad cenník, kontakt, podujatia a ochrana súkromia.
- `src/assets/` — fotografie a grafické podklady.
- `public/` — statické súbory kopírované do produkčnej zostavy.
- `config.example.php` — vzor SMTP konfigurácie.
- `composer.json` — PHP závislosti.
