# Notes App

[![CI](https://github.com/darkanonyrnous/notes-app/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/darkanonyrnous/notes-app/actions/workflows/ci-cd.yml)

**Eslatmalar daftari** is a full-stack notebook with an Uzbek interface. Write a note on your phone, then sign in on the web and refresh the list to find it by tag or by words in the title or body.

| Component | Implementation |
| --- | --- |
| [API](backend/src) | Express routes, JWT authentication, user-scoped queries and Prisma migrations |
| [Web](web/src) | React, Vite and React Router for editing, filtering and managing tags |
| [Mobile](mobile) | React Native and Expo with a local copy of the last unfiltered list |

## Try the app

Use Node.js 22 and npm. From the repository root, open three terminals.

**1. Start the API**

```sh
cd backend
npm ci
cp -n .env.example .env
```

Set a fresh random `JWT_SECRET` in the local `.env`. Keep that file out of Git. Check the SQLite path in `DATABASE_URL`, then run the following in the same terminal.

```sh
npx prisma generate
npx prisma migrate deploy
npm run dev
```

Open [the health endpoint](http://localhost:3000/health) and check for `{"status":"ok"}`.

**2. Open the web client**

```sh
cd web
npm ci
npm run dev
```

Follow the URL printed by Vite. Register a test account and add a note with the tags `study, exam`.

**3. Connect a phone**

On a trusted local network, set `API_URL` in [mobile/config.js](mobile/config.js) to the computer's LAN address on port 3000. Connect the phone to the same network.

```sh
cd mobile
npm ci
npx expo start
```

Open the project in a compatible Expo Go client, sign in with the same account and select the `study` tag. Edit the note on your phone, then reload the web client to see the change.

## Implementation details

[The schema](backend/prisma/schema.prisma) ties each note and tag to a user. Tags are unique per user. The [note service](backend/src/services/note.service.js) links existing tags during creation and scopes lookups to the authenticated user.

[GitHub Actions](.github/workflows/ci-cd.yml) checks the API and SQLite schema, builds the web client and exports the Android bundle. Successful main runs keep the build files as artifacts for 14 days. Hosting and APK signing are separate steps.

## O‘zbekcha qo‘llanma

Loyiha papkasida avval backend uchun `.env.example` asosida `.env` yarating va `JWT_SECRET` qiymatini yangilang.

### 1. Backend (avval shu ishga tushadi)

```bash
cd backend
npm ci
npx prisma generate
npx prisma migrate deploy
npm run db:seed                       # namuna ma'lumotlar (ixtiyoriy)
npm run dev                           # http://localhost:3000
```

Tekshirish: `curl http://localhost:3000/health` → `{"status":"ok"}`

### 2. Web

```bash
cd web
npm ci
npm run dev                           # http://localhost:5173
```

Backend ishlab turgan bo'lishi kerak.

### 3. Mobile (Expo — iOS/Android)

```bash
cd mobile
npm ci
```

**Muhim:** `mobile/config.js` faylida `API_URL` ni kompyuteringizning Wi-Fi IP manziliga
o'zgartiring (masalan `http://192.168.1.5:3000`). Telefon va kompyuter bir xil Wi-Fi'da
bo'lishi shart. Keyin:

```bash
npx expo start
```

Telefonda **Expo Go** ilovasini oching va QR-kodni skanerlang
(iPhone'da oddiy Kamera bilan ham bo'ladi).

To'liq qadamlar: `mobile/README.md`.

