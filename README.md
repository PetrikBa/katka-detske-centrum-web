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

## Lokálne spustenie

```bash
npm install
npm run dev
```

Vite vypíše lokálnu adresu, na ktorej si stránku môžete otvoriť.

## Dostupné príkazy

```bash
npm run dev      # vývojový server
npm run build    # kontrola TypeScriptu a produkčná zostava do dist/
npm run preview  # lokálny náhľad produkčnej zostavy
npm run lint     # kontrola ESLintom
```

## Produkčné nasadenie

1. Spustite `npm run build` a nahrajte obsah priečinka `dist/` na webhosting.
2. Na tom istom hostingu sprístupnite PHP endpoint `odoslat.php`. Formulár v `src/components/Booking.tsx` mu posiela dopyty cez JSON POST. Endpoint musí overovať Cloudflare Turnstile token a bezpečne odoslať údaje e-mailom.
3. Nainštalujte PHP závislosti príkazom `composer install` v prostredí s Composerom. Závislosť PHPMailer je uvedená v `composer.json`.
4. Nakonfigurujte SMTP údaje podľa `config.example.php`. Uložte skutočné heslo do lokálneho, nechráneného pred commitom konfiguračného súboru, a zabezpečte, aby ho nebolo možné stiahnuť z webu.

> PHP endpoint `odoslat.php` nie je súčasťou tohto repozitára. Samotné `npm run dev` spustí iba frontend; na odoslanie formulára je potrebný funkčný PHP endpoint.

## Štruktúra projektu

- `src/App.tsx` — skladá jednotlivé sekcie stránky.
- `src/components/` — formulár a obsahové komponenty, napríklad cenník, kontakt, podujatia a ochrana súkromia.
- `src/assets/` — fotografie a grafické podklady.
- `public/` — statické súbory kopírované do produkčnej zostavy.
- `config.example.php` — vzor SMTP konfigurácie.
- `composer.json` — PHP závislosti.
