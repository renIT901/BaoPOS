# BaoPOS: Complete Building Guide with Claude Code/Chat/Cowork

**Start Date**: Monday, May 27, 2026, 9:00 AM  
**Duration**: 12 weeks to App Store  
**Tools**: Claude Code + Claude Chat + GitHub + VS Code + Expo + Supabase  
**Workflow**: Solo development with daily Claude assistance

---

## PART 1: WHAT TOOLS YOU'LL USE

### Primary Tools (Core Development)

| Tool | Purpose | Free? | Setup Time |
|------|---------|-------|-----------|
| **VS Code** | Code editor (where you type code) | ✅ | 5 min |
| **Claude Code** | AI code generation (VS Code extension) | ✅ | 5 min |
| **Claude Chat** | Daily standups + strategy (browser) | ✅ | 0 min |
| **GitHub** | Version control (backup + collaboration) | ✅ | 15 min |
| **Expo** | Mobile app runner (iOS + Android) | ✅ | 10 min |
| **Node.js** | JavaScript runtime | ✅ | 10 min |
| **Supabase** | Backend database + auth | ✅ | 15 min |
| **React Native Paper** | Component library (npm package) | ✅ | 5 min |
| **Terminal** | Command line (comes with OS) | ✅ | 0 min |

**Total setup time**: 65 minutes

---

## PART 2: PRE-MONDAY PREPARATION (Saturday-Sunday)

### Saturday Morning (8:00 AM)

#### Step 1: Install Node.js

**Why**: All JavaScript/React Native tools need Node.js to run

**Download**:
- Mac: https://nodejs.org/en/download/
- Windows: https://nodejs.org/en/download/
- Linux: Follow website instructions

**Verify installation**:
```bash
node --version    # Should show v18+ or v20+
npm --version     # Should show v9+
```

**Time**: 10 minutes

---

#### Step 2: Install VS Code

**Why**: Your code editor (where you'll spend most time)

**Download**: https://code.visualstudio.com/

**Install normally**, then open it.

**Time**: 10 minutes

---

#### Step 3: Install Git (Version Control)

**Mac**:
```bash
xcode-select --install
```

**Windows**:
Download from https://git-scm.com/download/win

**Verify**:
```bash
git --version    # Should show v2.x or higher
```

**Time**: 10 minutes

---

#### Step 4: Install Xcode Command Line Tools (Mac Only)

**Why**: Needed for iOS simulator

**Install**:
```bash
xcode-select --install
```

**Also install full Xcode** (optional but recommended):
- Open Mac App Store
- Search "Xcode"
- Click Install (30+ GB, do while doing other things)

**Time**: 20 minutes (+ 30+ min for full Xcode in background)

---

#### Step 5: Install Android Studio (For Android Testing)

**Why**: Android emulator for testing on Android phones

**Download**: https://developer.android.com/studio

**Install**:
1. Open Android Studio
2. Go to Configure → SDK Manager
3. Install Android SDK (takes 10-20 mins)
4. Accept licenses

**Time**: 30 minutes

---

#### Step 6: Create GitHub Account (If Not Already)

**Why**: Save your code, backup, collaboration

**Go to**: https://github.com/signup

**Create account with**:
- Email: your-email@gmail.com
- Username: renIT901 (or your preferred)
- Password: strong password

**Time**: 5 minutes

---

### Saturday Afternoon (1:00 PM - Setup Your Workspace)

#### Step 7: Clone Your Repository Locally

**Your repo**: https://github.com/renIT901/BaoPOS

**In terminal**:
```bash
# Go to where you want your project
cd ~/projects    # or wherever you prefer

# Clone the repo
git clone https://github.com/renIT901/BaoPOS
cd BaoPOS

# Verify you're in the right place
pwd              # Should show /Users/yourname/projects/BaoPOS
ls -la           # Should show .git folder
```

**Time**: 5 minutes

---

#### Step 8: Install Node Dependencies

**Why**: Download all npm packages your project needs

**In terminal** (inside BaoPOS folder):
```bash
npm install
# This takes 3-5 minutes, lots of text will scroll by
```

**Verify**:
```bash
npm list          # Shows all installed packages
# Should show react-native, expo, etc.
```

**Time**: 5 minutes

---

#### Step 9: Install Claude Code Extension in VS Code

**Why**: Build code directly in your editor with AI assistance

**In VS Code**:
1. Click Extensions icon (left sidebar, looks like 4 squares)
2. Search: "Claude Code"
3. Find the official Claude extension (by Anthropic)
4. Click Install
5. Wait for installation (2-3 seconds)

**Verify**:
- You see a Claude icon in the left sidebar
- Close & reopen VS Code
- Claude icon still shows

**Time**: 5 minutes

---

#### Step 10: Sign Into Claude in VS Code

**Why**: Authenticate so Claude Code can generate code

**In VS Code**:
1. Click Claude icon (left sidebar)
2. Click "Sign in with Anthropic"
3. New browser window opens
4. Sign in with your Claude account (same email as this chat)
5. Grant permission
6. Return to VS Code
7. Verify you're signed in (see your email in Claude panel)

**Time**: 2 minutes

---

### Sunday (9:00 AM - Complete Remaining Setup)

#### Step 11: Create Supabase Project

**Why**: Database + authentication backend for your app

**Go to**: https://supabase.com

**Sign up**:
1. Click "Start your project"
2. Sign up with Google or email
3. Verify email

**Create project**:
1. New Project
2. Project name: "baoPOS" (lowercase)
3. Database password: **SAVE THIS** (you'll need it)
4. Region: Asia Pacific (Singapore) - closest to Philippines
5. Click "Create new project"
6. Wait 2-3 minutes for creation

**Time**: 5 minutes

---

#### Step 12: Get Supabase Keys

**Why**: Connect your app to Supabase

**In Supabase dashboard**:
1. Click on your project
2. Go to: Settings → API
3. Copy these:
   - **Project URL** (looks like: https://xxxxx.supabase.co)
   - **Anon Key** (long random string starting with eyJ...)

**Save somewhere safe** (you'll add to .env file)

**Time**: 2 minutes

---

#### Step 13: Create .env File

**Why**: Store sensitive keys (Supabase URL, keys) without committing to git

**In VS Code**:
1. Open BaoPOS folder: File → Open Folder
2. Navigate to BaoPOS, Open
3. Right-click in file explorer (left side)
4. New File
5. Name: `.env`
6. Add this content:

```
EXPO_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

Replace with your actual URL and key from Step 12

**Save** (Cmd+S or Ctrl+S)

**Important**: `.env` is already in `.gitignore`, so it won't accidentally commit to GitHub

**Time**: 3 minutes

---

#### Step 14: Load Database Schema

**Why**: Create tables (orders, items, customers, etc.) in Supabase

**In Supabase**:
1. Go to SQL Editor
2. Click "New Query"
3. Open this file: `WEEK_BY_WEEK_TECHNICAL_ROADMAP.md`
4. Find "Database Schema" section
5. Copy entire SQL block (starts with `CREATE TABLE users...`)
6. Paste into Supabase SQL editor
7. Click "Run" (triangle play icon)
8. Wait for completion (should see "Success")

**Verify**:
- Go to Tables view
- Should see: users, orders, order_items, items, customers, sync_queue

**Time**: 10 minutes

---

#### Step 15: Test Simulators

**Why**: Verify that iOS/Android emulators work before Monday

**In terminal** (inside BaoPOS folder):

**Start Expo**:
```bash
npm start
# Should show menu with options
```

**Launch iOS Simulator** (Mac only):
```bash
# In another terminal tab:
npx expo run:ios
# Should open iOS simulator automatically
```

**Launch Android Emulator**:
```bash
# In another terminal tab:
npx expo run:android
# Should open Android emulator automatically
```

**Verify**:
- Both show Expo app loading
- No major errors (warnings are OK)
- Can interact with app

**Time**: 10 minutes

---

#### Step 16: Verify GitHub Connection

**Why**: Make sure your local Git is connected to GitHub

**In terminal** (inside BaoPOS folder):

```bash
# Check git status
git status
# Should show: "On branch main" or "main branch"

# Check remote
git remote -v
# Should show: origin https://github.com/renIT901/BaoPOS.git

# Make a test commit
git add .
git commit -m "Initial setup: .env configured, dependencies installed"
git push origin main
# Should complete without errors
```

**Verify on GitHub**:
- Go to https://github.com/renIT901/BaoPOS
- Refresh page
- Should see your commit: "Initial setup: .env configured..."

**Time**: 5 minutes

---

#### Step 17: Open VS Code with Project

**Why**: Get ready for Monday morning

**In terminal**:
```bash
code .
# Opens VS Code with BaoPOS folder
```

**Organize VS Code**:
1. Open terminal inside VS Code (Ctrl+`)
2. Keep npm start running there
3. Maximize VS Code window
4. Keep it open for Monday

**Time**: 2 minutes

---

### Sunday Checklist (Before Sleep)

```
✅ Node.js installed (npm --version works)
✅ VS Code installed and opened
✅ Git installed (git --version works)
✅ Xcode/Android Studio installed
✅ GitHub account created
✅ BaoPOS repo cloned locally
✅ npm install completed
✅ Claude Code extension installed in VS Code
✅ Claude Code signed in
✅ Supabase project created
✅ Supabase keys saved
✅ .env file created with keys
✅ Database schema loaded
✅ Simulators tested (iOS + Android working)
✅ GitHub commit pushed
✅ VS Code open with BaoPOS folder
✅ Terminal ready for Monday
```

**If all ✅**: You're ready for Monday 9:00 AM

---

## PART 3: MONDAY MORNING (9:00 AM START)

### The Exact Sequence

#### 9:00 AM - Send Ready Message

**In this chat**:
```
Good morning! Ready to start BaoPOS.

Setup verified:
✓ All tools installed
✓ Supabase project created + schema loaded
✓ .env file configured
✓ VS Code + Claude Code ready
✓ Simulators working (iOS + Android)
✓ GitHub synced

Starting Week 1 now.
```

---

#### 9:05 AM - I Send You

I will send:
1. **Scaffold code** (4 files to copy-paste)
   - types/index.ts (all TypeScript interfaces)
   - services/supabase.ts (database connection)
   - services/auth.service.ts (signup/login logic)
   - store/authStore.ts (state management)

2. **Setup instructions** (exactly where to paste each file)

3. **First assignment** (what to build today)

4. **Monday schedule** (what each day this week)

---

#### 9:15 AM - You Start Coding

**Workflow**:

```
1. Read scaffold code I sent
2. Copy each file into correct folder
3. Save files (Cmd+S)
4. Terminal: npm start
5. See app reload in simulator
6. First error will appear
7. Copy error + code into Claude Code
8. Ask Claude Code: "Fix this error"
9. Get fix
10. Apply fix
11. Test
12. Repeat
```

**That's it. That's the workflow for 12 weeks.**

---

## PART 4: HOW TO USE CLAUDE CODE DURING DEVELOPMENT

### What is Claude Code?

Claude Code is Claude's code generation tool **inside VS Code**. You don't switch browsers. You generate code directly in your editor.

### Using Claude Code (Step-by-Step)

#### Scenario 1: Generate a New Component

**In VS Code**:
1. Right-click on a folder (e.g., `app/components`)
2. Select "Ask Claude" or use keyboard shortcut
3. Or: Click Claude icon (left sidebar) → Chat
4. Type your request:
   ```
   "Generate ProductGrid component that displays menu items in 2-column grid.
    Each item shows name and price. Tapping adjusts quantity with +/- buttons."
   ```
5. Claude Code generates the component
6. Review in preview pane
7. Click "Accept" or "Modify"
8. File is created in the folder
9. Test immediately: `npm start` (app reloads)

**Time**: 2 minutes per component

---

#### Scenario 2: Fix a Bug/Error

**When you see an error**:
1. Copy the error message from terminal
2. Right-click on the file with the error
3. Click "Ask Claude" → "Fix this error"
4. Paste:
   ```
   Error: "Cannot read property 'map' of undefined"
   In file: app/screens/OrderEntryScreen.tsx
   Line: 45
   ```
5. Claude sees the file context + error
6. Suggests exact fix
7. Apply the change
8. Test: app reloads, error gone

**Time**: <2 minutes per bug

---

#### Scenario 3: Add Feature to Existing Component

**You want to add** a new feature to an existing component:

1. Click Claude icon (left sidebar)
2. Click the component file (to give Claude context)
3. Ask:
   ```
   "Add customer name autocomplete dropdown to OrderEntryScreen.
    Show last 5 customers. Tapping selects customer."
   ```
4. Claude sees the whole file
5. Suggests exactly where to add code
6. Shows the new code to add
7. You apply it
8. Test

**Time**: 3-5 minutes per feature

---

#### Scenario 4: Create Multiple Files at Once

**When you need several related files**:

1. Ask Claude Code:
   ```
   "Create auth service with these functions:
    - signUp(email, password, businessName)
    - signIn(email, password)
    - signOut()
    - getSession()
    
    Use Supabase client from services/supabase.ts"
   ```
2. Claude generates `services/auth.service.ts`
3. You copy it in
4. Test the auth flow
5. Done

**Time**: 5 minutes for multiple files

---

### Claude Code Keyboard Shortcuts

```
Mac:
  Cmd+K → Open Claude Code chat
  Cmd+Shift+P → "Claude: Create file" (new component)
  Right-click → "Ask Claude" (on file/folder)

Windows:
  Ctrl+K → Open Claude Code chat
  Ctrl+Shift+P → "Claude: Create file"
  Right-click → "Ask Claude"
```

---

## PART 5: HOW TO USE CLAUDE CHAT (Browser) DURING DEVELOPMENT

### What is Claude Chat?

Claude Chat is the **browser version** where you have longer conversations. Use this for:
- Daily standups
- Architecture questions
- Strategy/business discussions
- Complex debugging (when Claude Code isn't enough)

### Daily Standup Workflow (5 minutes/day)

**Every evening at 5:00 PM**, send in chat:

```
Day 1 Standup:

COMPLETED:
✓ Created Supabase connection service
✓ Auth store with Zustand
✓ TypeScript types for User, Order, etc.

IN PROGRESS:
→ LoginScreen component

BLOCKERS:
None

NEXT:
SignupScreen tomorrow

Code: https://github.com/renIT901/BaoPOS/commit/abc123
Lines: 250 new lines, mostly boilerplate

Questions:
- Should I add password validation here or in backend?
```

I respond with:
- Code review feedback
- Suggestions for next steps
- Architecture clarifications
- New features if needed

---

### Using Claude Chat for Complex Questions

**During the day**, if Claude Code can't solve something:

1. Send in browser chat:
   ```
   "I'm getting CORS error connecting to Supabase from Expo.
    Error: 'No 'Access-Control-Allow-Origin' header'
    
    Supabase URL: https://xxx.supabase.co
    Expo dev server: localhost:8081
    
    What's the fix?"
   ```

2. I investigate and respond with solution
3. You apply it
4. Test

---

## PART 6: DAILY DEVELOPMENT WORKFLOW (Monday - Week 8)

### Every Morning (9:00 AM)

```
1. Terminal: npm start
   (Keep running in background)

2. Open: https://chat.claude.ai
   (This browser tab)

3. Send: 
   "Day X standup:
    Done: [what you built yesterday]
    Today: [what you're building today]
    Blockers: [if any]"

4. I respond with code suggestions for today

5. Start coding in VS Code
```

### During the Day (9:00 AM - 5:00 PM)

```
VS Code (where you spend time):
├─ Left sidebar: File explorer
├─ Main: Code editor
├─ Bottom: Terminal with npm start
└─ Claude icon: Claude Code for generation

When stuck:
├─ Right-click file → "Ask Claude"
├─ Describe problem
├─ Get fix immediately
└─ Apply and test

When confused about architecture:
├─ Switch to browser chat
├─ Ask question
├─ Get detailed explanation
└─ Continue coding
```

### Every Evening (5:00 PM)

```
1. Test on simulators (iOS + Android)
2. git add .
3. git commit -m "Day X: [what you built]"
4. git push origin main
5. Send standup message in chat
6. I review and respond
7. Go to sleep
```

---

## PART 7: GITHUB WORKFLOW (Weekly)

### Why GitHub?

- **Backup**: If laptop dies, code is safe in cloud
- **History**: Can see every change you made
- **Collaboration**: Easy to share with me
- **Portfolio**: Shows your work to future employers/investors

### Weekly GitHub Routine

#### Every Day (Quick)

```bash
# In terminal (inside BaoPOS folder):

# Before stopping work:
git add .
git commit -m "Day 1: Built auth service + UI components"
git push origin main

# Verify:
Open https://github.com/renIT901/BaoPOS
Refresh page
See your new commit at top
```

#### Every Friday (Review)

```bash
# See what you built this week:
git log --oneline -10
# Shows last 10 commits

# Check commits:
git show HEAD
# Shows what changed in latest commit
```

#### Commit Message Format

**Good commit messages** help you understand what you did:

```
git commit -m "Week 1 Day 1: Setup auth service, types, Supabase connection"
git commit -m "Week 1 Day 2: LoginScreen + SignupScreen components"
git commit -m "Week 1 Day 3: Navigation between screens"
git commit -m "Week 1 Day 4: OrderEntryScreen product grid"
git commit -m "Week 1 Day 5: Order entry submission + local save"
```

---

## PART 8: TOOLS REFERENCE (QUICK LOOKUP)

### When You Need...

| Need | Tool | Command |
|------|------|---------|
| Generate code | Claude Code (VS Code) | Right-click → Ask Claude |
| Fix error | Claude Code | Paste error → Ask Claude |
| Quick question | Claude Chat (browser) | Type in chat.claude.ai |
| Complex debug | Claude Chat | Describe problem in detail |
| Run app | Terminal | `npm start` |
| See code | VS Code | Click file |
| Save changes | VS Code | Cmd+S |
| Commit code | Terminal | `git commit -m "message"` |
| Push to GitHub | Terminal | `git push origin main` |
| See status | Terminal | `git status` |
| Check logs | Terminal | `git log --oneline` |
| Create database | Supabase Dashboard | SQL Editor |
| Check database | Supabase Dashboard | Tables view |
| Test iOS | Terminal | `npx expo run:ios` |
| Test Android | Terminal | `npx expo run:android` |

---

## PART 9: WEEK-BY-WEEK OVERVIEW (With Tools)

### Week 1: Foundation (Scaffolding + Auth)

**What you're building**: Setup, services, authentication

**VS Code usage**:
- Create folders (app/services, app/store, app/types)
- Paste scaffold code files
- Edit for your customizations

**Claude Code usage**:
- Generate auth service (3 functions)
- Generate auth store (Zustand)
- Fix TypeScript errors as they appear

**Claude Chat usage**:
- Daily standups (5 min each)
- Questions about architecture
- Code reviews on PRs (via standup)

**GitHub usage**:
- Daily commits (git add . → git commit → git push)
- One commit per day minimum

**Supabase usage**:
- Monitor database (see if rows created when testing signup)
- Check tables schema

**Terminal usage**:
- `npm start` (kept running)
- `npx expo run:ios` / `android` (testing)
- `git` commands (commits + push)

---

### Week 2: Authentication UI

**What you're building**: LoginScreen, SignupScreen, Navigation

**Claude Code**: Generate screens, fix styling issues

**Claude Chat**: Clarify navigation structure, discuss UX

**GitHub**: Daily commits with feature names

**Terminal**: Test login/signup flow on simulators

---

### Week 3: Core Feature (Order Entry)

**What you're building**: ProductGrid, OrderEntryScreen, real-time math

**Claude Code**: Generate each component, fix bugs

**Claude Chat**: Debug sync issues, discuss UI improvements

**GitHub**: Commit working order entry by Friday

**Terminal**: Test order submission on simulators

---

### Week 4: Dashboard & Polish

**What you're building**: Dashboard screen, animations, error states

**Claude Code**: Generate dashboard components, animations

**Claude Chat**: Performance discussion, final polish advice

**GitHub**: Final MVP code clean

**Terminal**: Full app testing, no major bugs

---

### Weeks 5-8: Testing & Launch

**Claude Code**: Minimal new code, mostly bug fixes

**Claude Chat**: Store asset design, app store submission help

**GitHub**: Bug fix commits, release branch

**Terminal**: Build preparation, signing certificates

**Supabase**: Monitor production data as you test

---

## PART 10: COMMON ISSUES & SOLUTIONS

### Issue 1: "npm start" Doesn't Work

**Symptoms**: Terminal shows error when running `npm start`

**Fix**:
1. Make sure you're in BaoPOS folder: `pwd` should show `.../BaoPOS`
2. Delete `node_modules`: `rm -rf node_modules`
3. Delete lock file: `rm package-lock.json`
4. Reinstall: `npm install`
5. Try again: `npm start`

**Time to fix**: 5 minutes

---

### Issue 2: "npm ERR!" When Installing

**Symptoms**: Installation fails with errors

**Potential fixes**:
```bash
# Clear npm cache
npm cache clean --force

# Try install again
npm install

# If still fails, delete everything and restart
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

---

### Issue 3: Simulator Won't Launch

**Symptoms**: `npx expo run:ios` or `android` hangs or fails

**Mac (iOS)**:
```bash
# Kill existing processes
killall "iPhone Simulator"
killall Simulator

# Try again
npx expo run:ios
```

**Windows/Android**:
```bash
# Make sure Android Studio is running
# Restart Android emulator from Android Studio

# Try again
npx expo run:android
```

---

### Issue 4: "Cannot find Supabase" Error

**Symptoms**: App crashes on startup with database error

**Fix**:
1. Check `.env` file has correct SUPABASE_URL and ANON_KEY
2. Verify Supabase project is running (check dashboard)
3. Check internet connection
4. Restart app: stop `npm start`, run again

---

### Issue 5: Git Push Fails

**Symptoms**: `git push` shows errors

**Fix**:
```bash
# Check if you can connect to GitHub
git remote -v
# Should show: origin https://github.com/renIT901/BaoPOS.git

# If not set up, add it:
git remote add origin https://github.com/renIT901/BaoPOS.git

# Try push again
git push origin main
```

---

### Issue 6: Claude Code Won't Connect

**Symptoms**: Claude icon shows "Sign in" but clicking does nothing

**Fix**:
1. Close VS Code completely
2. Reopen VS Code
3. Click Claude icon
4. Click "Sign in with Anthropic"
5. Complete login in browser

---

## PART 11: DIRECTORY STRUCTURE YOU'LL BUILD

**By end of Week 1**, your folder structure will look like:

```
BaoPOS/
├── .git/                    (Created by git, don't touch)
├── .gitignore               (Files to ignore in git)
├── .env                     (Your secrets - not in git)
├── node_modules/            (Downloaded packages)
├── package.json             (Project dependencies)
├── package-lock.json        (Version locks)
├── App.tsx                  (Main app entry)
├── app.json                 (Expo config)
├── app/
│   ├── types/
│   │   └── index.ts         (TypeScript interfaces)
│   │
│   ├── services/
│   │   ├── supabase.ts      (Database connection)
│   │   └── auth.service.ts  (Auth functions)
│   │
│   ├── store/
│   │   └── authStore.ts     (State management)
│   │
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.tsx
│   │   │   └── SignupScreen.tsx
│   │   ├── orders/
│   │   │   ├── OrderEntryScreen.tsx
│   │   │   └── OrdersListScreen.tsx
│   │   └── dashboard/
│   │       └── DashboardScreen.tsx
│   │
│   ├── components/
│   │   ├── ProductGrid.tsx
│   │   ├── OrderSummary.tsx
│   │   └── ...
│   │
│   ├── navigation/
│   │   ├── RootNavigator.tsx
│   │   ├── AuthNavigator.tsx
│   │   └── MainNavigator.tsx
│   │
│   └── utils/
│       └── theme.ts         (Colors, spacing, fonts)
│
├── docs/                    (Your documentation)
│   ├── MODERN_UI_UX_DESIGN_SYSTEM.md
│   ├── APPLICATION_SPECIFICATION.md
│   └── ...
│
└── README.md                (Project overview)
```

---

## PART 12: RESOURCES & DOCUMENTATION

### During Development, Reference These Files

**In this chat**:
- `WEEK_BY_WEEK_TECHNICAL_ROADMAP.md` — Detailed week 1-2 with code examples
- `REACT_NATIVE_COMPONENTS.md` — Component code (copy-paste ready)
- `NAVIGATION_AND_SETUP.md` — Navigation setup
- `MODERN_UI_UX_DESIGN_SYSTEM.md` — Design tokens + colors
- `MONDAY_STARTUP_GUIDE.md` — Claude Code setup

**Online documentation**:
- React Native: https://reactnative.dev/docs/getting-started
- Expo: https://docs.expo.dev/
- Supabase: https://supabase.com/docs
- TypeScript: https://www.typescriptlang.org/docs/
- React Navigation: https://reactnavigation.org/docs/getting-started
- React Native Paper: https://callstack.github.io/react-native-paper/

### Quick Search Strategy

When stuck:
1. Check our documentation first (WEEK_BY_WEEK_TECHNICAL_ROADMAP.md)
2. Search React Native docs
3. Ask Claude Code (right-click → Ask Claude)
4. Send standup message in chat if still stuck

---

## PART 13: COMPLETE MONDAY 9:00 AM CHECKLIST

**Before you send "ready" message, verify ALL**:

```
DEVELOPMENT TOOLS:
☐ Node.js installed (npm --version works)
☐ VS Code installed and working
☐ Git installed (git --version works)
☐ Terminal opens without errors

MOBILE TESTING:
☐ Xcode Command Line Tools installed (Mac only)
☐ Android Studio installed or skipped (can emulate only)
☐ iOS simulator launches (npx expo run:ios)
☐ Android emulator launches or skipped (npx expo run:android)

BACKEND:
☐ Supabase account created
☐ Supabase project "baoPOS" created
☐ Database schema loaded (tables visible in Supabase)
☐ .env file created with SUPABASE_URL and ANON_KEY

CODE EDITOR:
☐ VS Code opened with BaoPOS folder
☐ Claude Code extension installed
☐ Claude Code signed in (see your email in sidebar)
☐ Terminal tab visible (showing npm start ready)

VERSION CONTROL:
☐ GitHub account has BaoPOS repo
☐ Local git configured (git status shows "On branch main")
☐ Can push to GitHub (git push works)
☐ One test commit pushed to GitHub

PROJECT:
☐ npm install completed (no errors)
☐ npm start works (Expo dev server runs)
☐ Simulators launch (both iOS and Android, or at least one)
☐ App shows Expo splash screen

DOCUMENTATION:
☐ Downloaded all documents (in /mnt/user-data/outputs/)
☐ Read: 01_FINAL_SUMMARY_YOU_ARE_READY.md
☐ Read: MONDAY_STARTUP_GUIDE.md
☐ Read: APPLICATION_SPECIFICATION.md
☐ Bookmarked: WEEK_BY_WEEK_TECHNICAL_ROADMAP.md (for during build)

MENTAL:
☐ Ready to code for 160 hours
☐ Clear about MVP scope (no feature creep)
☐ Understand this is an investment in your business
☐ Excited to build 🚀
```

**All ☐ checked?** → Send "ready" message at 9:00 AM Monday

---

## PART 14: TOOLS SUMMARY TABLE

### Desktop Tools (Installed Locally)

| Tool | Purpose | Installation | Size | Notes |
|------|---------|--------------|------|-------|
| Node.js | JavaScript runtime | Download from nodejs.org | 200 MB | v18+ required |
| VS Code | Code editor | Download from code.visualstudio.com | 300 MB | Main development tool |
| Git | Version control | xcode-select (Mac), download (Windows) | 100 MB | Track code changes |
| Xcode CLI | iOS building (Mac) | xcode-select --install | 5 GB | Mac only |
| Xcode Full | iOS simulator (optional) | App Store | 30+ GB | Mac only, optional |
| Android Studio | Android emulator | download.android.com | 1-3 GB | Android testing |

### Cloud Services (Free Tier)

| Service | Purpose | Cost | Signup Time | Data Limit |
|---------|---------|------|-------------|-----------|
| GitHub | Version control | Free | 5 min | Unlimited |
| Supabase | Database + auth | Free | 10 min | Practical limit: 10M rows |
| Expo | Build service | Free | Part of npm | 30 builds/month free |

### VS Code Extensions

| Extension | Purpose | Install | Keyboard Shortcut |
|-----------|---------|---------|-------------------|
| Claude Code | AI code generation | Search "Claude Code" | Cmd+K / Ctrl+K |
| Prettier | Code formatter | Optional, npm install | N/A |
| ES7 Snippets | React shortcuts | Optional | N/A |

### npm Packages (Downloaded with `npm install`)

```
Core:
- react-native: Mobile framework
- expo: App runner
- react-navigation: Screen navigation
- react-native-paper: Component library
- supabase: Database client
- zustand: State management

Utilities:
- typescript: Type checking
- axios: HTTP requests
- date-fns: Date formatting
- uuid: Unique IDs
```

---

## FINAL CHECKLIST: READY FOR MONDAY?

### You Have:

✅ Complete app specification (features, UI, cost)  
✅ Modern design system (colors, spacing, components)  
✅ Week-by-week roadmap (exactly what to build each day)  
✅ React Native component examples (copy-paste code)  
✅ Navigation setup (tab structure, auth flow)  
✅ All tools downloaded (Node, VS Code, Git)  
✅ GitHub repo cloned (code backed up)  
✅ Supabase configured (database ready)  
✅ Claude Code installed (AI assistance ready)  
✅ This guide (complete build instructions)  

### You're Ready To:

✅ Generate code with Claude Code (30 seconds per component)  
✅ Test on iOS + Android simulators (instant feedback)  
✅ Commit to GitHub daily (version control)  
✅ Get code reviews in chat (daily standups)  
✅ Build complete app (8 weeks to App Store)  

---

**Monday 9:00 AM: Send "Ready to start" message**

I'll send:
- Scaffold code (4 files)
- Week 1 Day 1 assignment
- Code review process
- Daily standup template

**You'll build**:
- 160 hours over 12 weeks
- 4 main screens
- Offline-first sync
- Modern UI
- Complete POS app

**Result**:
- App on App Store (Week 8)
- Paying customers (Month 6+)
- ₱100k+ revenue potential (Year 1)

---

**See you Monday morning. Let's build. 🚀**
