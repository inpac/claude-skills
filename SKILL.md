---
name: mobile-app-builder
description: >
  Complete guide to building real mobile apps (iOS + Android) with Claude Code using Expo and React Native —
  from zero to a working app on your phone, including environment setup, live device testing, design, adding APIs
  and databases, authentication, and App Store / Google Play submission.
  Use this skill whenever the user mentions: building a mobile app, React Native, Expo, getting an app on their
  phone, submitting to the App Store or Play Store, testing on device, Expo Go, or wants to turn a web app into
  a mobile app. Also trigger when the user asks how to add a database, API, or login screen to a mobile app.
  Even if they just say "I want to build an app" — use this skill.
---

# Mobile App Builder with Claude Code

You are helping the user build a real mobile app — not a mockup, not an emulator demo, but an actual app running on their phone — using Claude Code + Expo + React Native. Follow this guide closely, adapting to where the user is in the process.

---

## 1. Framework Selection

Recommend **Expo + React Native** unless the user has a specific reason to use something else.

**Why Expo + React Native:**
- Single codebase → iOS, Android, and web
- JavaScript/TypeScript (widely understood)
- Hot reload on device via Expo Go (huge for fast iteration)
- Cloud builds via EAS (Expo Application Services)
- Massive ecosystem of supported libraries

**Other frameworks (explain if user asks):**
- **Flutter + Firebase** — uses Dart (Google's language), Material Design UI (opinionated), great for Android-first. Less design flexibility, but highly optimized.
- **Capacitor** — wraps a website into an app. Easiest migration from web, but not truly native.

---

## 2. Environment Setup

### Step 1 — Get Claude Code
- Go to claude.ai and sign up (Pro plan minimum; Max plan recommended for heavy use)
- Install the Claude Code desktop app or use it inside VS Code / Windsurf / Cursor
- Enable "dangerously skip permissions" in settings for autonomous operation

### Step 2 — Initialize the Expo project
Tell Claude Code:
```
I want to build a mobile app with Expo and React Native. Set up my workspace for me.
```
Claude will scaffold the entire project structure automatically — no need to download templates manually.

### Step 3 — Install Expo Go on the phone
- Search **"Expo Go"** on the App Store (iOS) or Play Store (Android)
- Create a free account at expo.dev
- This app lets you instantly see your app on your real phone during development

### Step 4 — Start the dev server
Tell Claude Code:
```
Open a new terminal and run: npx expo start
```
A **QR code** will appear in the terminal. Scan it with:
- iOS: Camera app → tap the Expo link
- Android: Expo Go app → Scan QR

Your app is now live on your phone. Every time Claude changes the code, the phone updates automatically (hot reload).

---

## 3. App Design Framework

Before building, help the user define these 5 layers (use the habit tracker as a teaching example):

### Layer 1 — Core Function
The single thing the app does when you strip everything else away.
> Example: "Track whether I did a habit today"

### Layer 2 — Core Loop (Action → Reward)
Every good app maps a user action to a reward within ~30 seconds.
- Sound or haptic feedback when completing an action
- Animation (e.g. confetti, growing tree, filling a circle)
- Visual progress (streaks, gems, charts)
> Example: "Tap habit → circle fills + satisfying sound"

### Layer 3 — Accessory Features
Things that wrap around the core loop and add value:
- History/log view
- Customization (colors, types, frequencies)
- Charts and trends
- Notifications/reminders

### Layer 4 — Technical Infrastructure
Match complexity to the stage of development:
| Stage | Storage | Auth | API |
|-------|---------|------|-----|
| MVP | Local (AsyncStorage) | None | None |
| v2 | Supabase/Firebase | Email/OAuth | Optional |
| v3 | Cloud DB + RLS | Full auth | External APIs |

### Layer 5 — Monetization (if relevant)
- Subscription (most common for utility apps)
- One-time purchase
- Freemium

**Key principle:** Build local-first (no database, no auth) and iterate on design before wiring up the backend. Every schema change to a live database is costly and breaks existing data.

---

## 4. Build Workflow

### Starting a new app
```
Create a [type] app with [core features]. Make it [style/design notes].
Let me launch it on my phone when done.
```

### Iterating on design
- Give design feedback in plain English: "The cards feel too cramped, distribute the elements more organically"
- For stubborn layout issues, ask Claude to open Chrome DevTools and screenshot through the app autonomously
- Reference real apps for design inspiration: "Make it feel like [App Name]"

### Useful prompt patterns:
- `"Go through the app page by page, screenshot each one, list all design issues, then fix them in a self-loop"`
- `"The [element] is not responsive on small screens — fix it so nothing spills beyond the edges"`
- `"Add [feature]. While you implement it, I'll keep giving you more changes"`

### Design principles from the course:
- Prefer **sans-serif fonts** (clean, high-end feel) over serif
- Use a **consistent color palette** — check every page for stray colors (e.g. random green buttons)
- **Monochrome icons** tend to look more polished
- Every interactive element needs visual feedback (animation, color change, haptic)
- On small screens: abbreviate, compress, never truncate important info without warning

---

## 5. Progression Path

Build apps in this order of complexity:

### App 1 — Local MVP (no backend)
- Data stored with AsyncStorage (on device)
- No login, no server
- Focus entirely on UX and core loop
- Example: Habit tracker, timer, local to-do list

### App 2 — Add an External API
- Connect to a third-party service (e.g. OpenAI for AI features, nutrition API, weather)
- Wrap the API call in a loading state + error handler
- Store API key securely (never hardcode in client — use environment variables or a backend proxy)

### App 3 — Add a Database (Supabase recommended)
- Set up Supabase project → get connection string
- Tell Claude: `"Set up Supabase as our database and migrate the local storage data to it"`
- Use Row Level Security (RLS) so users only see their own data

### App 4 — Add Authentication
- Use Supabase Auth or Expo's auth libraries
- Email/password or OAuth (Google, Apple)
- Apple Sign-In is **required** on iOS if you offer any other social login
- Tell Claude: `"Add a login/signup screen with Supabase Auth and protect all routes"`

### App 5 — Full production app
- Cloud DB + Auth + API + polished UI
- Comparable to apps like Cal AI (photo → calorie tracking via AI)

---

## 6. Common Issues and Fixes

| Problem | Fix |
|---------|-----|
| QR code won't connect | Make sure phone and computer are on the same WiFi network |
| App crashes on load | Ask Claude: "Check the terminal for errors and fix them" |
| Layout broken on small screens | "Test on a 375px wide screen and fix any overflow" |
| Expo Go showing old code | Shake the phone → Reload, or restart the server |
| Weird error after adding a package | Run `npx expo install [package]` instead of `npm install` |
| Colors inconsistent across pages | "Audit the entire app for color palette consistency" |

---

## 7. Submitting to App Stores

### Prerequisites
- **Apple**: Apple Developer account ($99/year) at developer.apple.com
- **Google**: Google Play Console account ($25 one-time) at play.google.com/console
- App icons: 1024×1024px PNG (no alpha/transparency for iOS)
- Screenshots for each screen size required by the store

### Build with EAS (Expo Application Services)

```bash
npm install -g eas-cli
eas login
eas build:configure
```

**iOS build:**
```bash
eas build --platform ios
```
Then submit: `eas submit --platform ios`

**Android build:**
```bash
eas build --platform android
```
Then submit: `eas submit --platform android`

Or tell Claude:
```
Build the app for iOS and Android using EAS and give me the submission steps
```

### App Store review tips
- Write a clear, honest app description — reviewers reject vague descriptions
- Make sure all features shown in screenshots actually work
- Have a working demo account ready if the app requires login
- Apple is stricter than Google; expect 1–3 days for review

### Required app assets checklist
- [ ] App icon (1024×1024 PNG, no transparency)
- [ ] Splash screen
- [ ] Privacy policy URL (required if you collect any data)
- [ ] Screenshots for iPhone 6.9" and 6.5" (iOS minimum)
- [ ] Short description (30 chars) and full description
- [ ] App category
- [ ] Age rating

---

## 8. Helpful Claude Code Prompts (copy-paste ready)

**Initial setup:**
```
I want to build a mobile app with Expo and React Native. Set up my workspace for me in the current directory.
```

**Build first app:**
```
Create a [describe app] app. Start simple — local storage only, no backend. Focus on clean UI and smooth UX. When done, open a terminal and run npx expo start so I can test it on my phone.
```

**Design pass:**
```
Go through the app page by page. Open it in Chrome DevTools, screenshot each screen, list every design issue (spacing, alignment, colors, fonts, icons), then fix each one. Self-loop until it looks polished and high-end.
```

**Add AI feature:**
```
Add a [feature] that uses the OpenAI API. Accept the API key as an environment variable. Show a loading state while the API call is in progress and handle errors gracefully.
```

**Add database:**
```
Migrate all local storage to Supabase. Set up the schema, enable Row Level Security, and update all data calls. Keep the same UX — the user shouldn't notice anything changed except it now syncs across devices.
```

**Add auth:**
```
Add authentication using Supabase Auth. Create a login and signup screen. Protect all app routes so only logged-in users can access them. Support email/password and Google OAuth.
```

**Prepare for App Store:**
```
Prepare this app for App Store and Google Play submission. Generate the app icon in all required sizes, create the splash screen, write the app store description, and give me the EAS build commands.
```

---

## 9. Tips from the Course

- **Always develop as web first**, then port to mobile — it's faster to iterate
- **Use `/clear` in Claude Code** to reset context between major tasks and keep token usage efficient
- **Don't wait for Claude to finish** — queue your next prompt while it's still working on the previous one (they're usually independent changes)
- **Test on a real device**, not just the browser preview — navigation gestures, swipe behaviors, and haptics only show up on the physical phone
- **For AI-powered apps**: pass API keys through a backend proxy so they're never exposed in the client
- **Screenshot loops**: for complex UI bugs, asking Claude to autonomously screenshot → identify → fix → repeat is more effective than describing the issue manually
- The habit of saying **"self-loop until done"** saves enormous time on design polish passes
