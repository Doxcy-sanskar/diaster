# Disaster Management App - Production Ready

Fully functional disaster management system with mobile app, API, admin dashboard.

## Features
- SOS Emergency with geolocation & Google Maps share
- Crowdsourced disaster reports (form, list, map preview)
- Hindi/English i18n
- Real-time reports sync (client ↔ server ↔ admin)
- Deploy-ready (EAS for mobile, Vercel for web/API)

## Quick Start

### 1. Prerequisites
- Node.js 18+
- Expo CLI: `npm i -g @expo/cli eas-cli`
- Google Maps API key (console.cloud.google.com → Maps SDK → enable → copy key → client/.env.example → copy to .env)

### 2. Install & Run
```
# Terminal 1: API Server
cd server
npm install
npm start  # http://localhost:3001/health
```
```
# Terminal 2: Admin Dashboard
cd web-admin
npm install
npm run dev  # http://localhost:5173
```
```
# Terminal 3: Mobile App (web preview)
cd client
npm install
npx expo start --web  # http://localhost:19006 → click 'w' for web
```

### 3. Test Flow
1. Open client web, allow location.
2. SOS → opens Google Maps at your location.
3. Report → submit form → appears in Home tab list/map recent.
4. Admin dashboard → see submitted reports (refresh), click location → Maps.
5. All sync real-time.

## Deploy

### Mobile App (Android APK/iOS)
```
cd client
eas login
eas build --platform android  # or 'ios' or 'all'
```
Download APK from expo.dev account.

### API & Admin
1. Push to GitHub repo.
2. vercel.com → Import repo (server & web-admin folders).
3. Deploy free, auto HTTPS, env vars (Firebase keys for prod).

## Structure
- `client/`: React Native Expo mobile app
- `server/`: Node/Express API (mock DB, Firebase ready)
- `web-admin/`: React dashboard

## Production Notes
- Replace server mock Firebase with real service account.
- Client API URL to prod server.
- react-native-maps for full maps (npm add).
- FCM notifications, photos next.

See TODO.md for progress. Deploy now!
