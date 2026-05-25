# BaoPOS Monday Launch - Preparation Checklist

**Your Start Date**: Monday, May 27, 2026  
**Your GitHub**: https://github.com/renIT901/BaoPOS  
**Timeline to MVP**: 8 weeks  
**Your Commitment**: 15-20 hrs/week

---

## SATURDAY PREPARATION (3-4 hours)

### Tools Installation (2.5 hours)

These take time to download, so start Saturday!

```bash
# 1. Install Node.js (15 mins)
Visit: https://nodejs.org/
Download: LTS version
Install normally
Verify: node --version && npm --version

# 2. Install VS Code (10 mins)
Visit: https://code.visualstudio.com/
Download appropriate version (Mac/Windows/Linux)
Install normally

# 3. Install Xcode (CLI Tools) - MAC ONLY (20 mins)
# If you're on Mac:
xcode-select --install
# Accept the license

# 4. Install Xcode fully (30 mins)
# Mac App Store → Search "Xcode" → Install
# This is large (~12GB), do this while doing other things

# 5. Install Android Studio (30 mins)
Visit: https://developer.android.com/studio
Download
Install
Accept all licenses during setup

# Verify all installed
node --version          # Should show v18+
npm --version          # Should show v9+
java --version         # Should show version
```

### Clone Repository (10 mins)

```bash
# In terminal:
cd ~/projects  # or your preferred location
git clone https://github.com/renIT901/BaoPOS
cd BaoPOS
npm install    # This takes 3-5 mins
```

### Verify Development Environment (20 mins)

```bash
# Test everything works
npm start

# In another terminal:
npx expo run:ios    # If on Mac with Xcode
npx expo run:android  # If you have Android Studio

# You should see:
# iOS: Simulator launches with Expo app
# Android: Emulator launches with Expo app
```

### VS Code Setup (15 mins)

```
1. Open VS Code
2. Go to Extensions (sidebar → Extensions icon)
3. Search: "Claude Code"
4. Install the official Claude extension
5. Go to Settings (Cmd+,)
6. Search: "Claude"
7. Sign in with your Anthropic account
8. Verify Claude icon appears in sidebar
```

### Create Environment File (5 mins)

```bash
# In BaoPOS folder:
cat > .env << 'EOF'
EXPO_PUBLIC_SUPABASE_URL=https://placeholder.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=placeholder
EOF

# You'll update this Monday after creating Supabase project
```

---

## SUNDAY PREPARATION (1-2 hours)

### Create Supabase Project (15 mins)

```
1. Go to https://supabase.com
2. Sign in or create account
3. New Project
4. Name: "baoPOS"
5. Password: (generate secure one)
6. Region: Asia/Singapore (closest to PH)
7. Wait for project to create (~2 mins)
8. Click into project dashboard
9. Copy:
   - Project URL (Settings → API → URL)
   - Anon key (Settings → API → Key)
```

### Update .env File (5 mins)

```bash
# In BaoPOS folder:
cat > .env << EOF
EXPO_PUBLIC_SUPABASE_URL=https://XXXXXX.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=XXXXXX
EOF

# Replace XXXXXX with your actual values from Supabase
```

### Prepare Database Schema (20 mins)

```
1. In Supabase dashboard
2. Go to SQL Editor
3. Create new query
4. Copy entire schema from WEEK_BY_WEEK_TECHNICAL_ROADMAP.md
5. Paste into SQL editor
6. Click "Run"
7. Verify tables created: orders, items, customers, users, etc.
```

### Push to GitHub (10 mins)

```bash
cd BaoPOS

# Check what's new
git status

# Stage all
git add .

# Commit
git commit -m "Initial setup: .env, Supabase config"

# Push
git push origin main

# Verify on GitHub: https://github.com/renIT901/BaoPOS
```

### Review Documentation (30 mins)

Read these files to prepare:
- [ ] MONDAY_STARTUP_GUIDE.md (you're reading now)
- [ ] WEEK_BY_WEEK_TECHNICAL_ROADMAP.md (Week 1 plan)
- [ ] REACT_NATIVE_COMPONENTS.md (what you'll code)

---

## SUNDAY EVENING FINAL CHECK

- [ ] Node.js installed (`node --version` works)
- [ ] npm installed (`npm --version` works)
- [ ] VS Code installed and opens
- [ ] Xcode CLI tools installed (Mac only)
- [ ] Android Studio installed
- [ ] BaoPOS cloned locally
- [ ] `npm install` completed
- [ ] `npm start` works
- [ ] iOS simulator launches (Mac)
- [ ] Android emulator launches
- [ ] Claude Code extension installed in VS Code
- [ ] Supabase project created
- [ ] Database schema loaded
- [ ] .env file updated with credentials
- [ ] Pushed to GitHub

**If all checked ✓**: You're ready for Monday!

---

## MONDAY MORNING SEQUENCE

### 8:45 AM - Final Verification (5 mins)

```bash
cd ~/projects/BaoPOS

# Verify everything still works
npm start

# Open simulators in separate terminals
npx expo run:ios
npx expo run:android
```

**Goal**: See Expo app running on both simulators

### 9:00 AM - Send Ready Message

Send to me (in this chat):

```
Good morning! Ready to start.

Setup verified:
✓ Dev environment working
✓ Supabase project created + schema loaded
✓ VS Code + Claude Code ready
✓ Simulators running iOS + Android
✓ GitHub synced

Ready for:
1. Your code suggestions
2. Week 1 scaffold
3. Daily standups

Let's build! 🚀
```

### 9:05 AM - I'll Send You

1. **Week 1 Scaffold Code**
   - Base services/supabase.ts
   - Base services/auth.service.ts
   - Base types/index.ts
   - RootNavigator

2. **Setup Instructions**
   - Copy these 4 files into your project
   - Run `npm start`
   - See app update live

3. **First Assignment**
   - "Start with auth services"
   - I'll help via Claude Code
   - Right-click → Ask Claude

### 9:15 AM - You Start Coding

```
1. Copy scaffold code I send
2. Paste into project folders
3. npm start (reload)
4. See app update
5. First code generation via Claude Code
6. I review in real-time
```

### 10:00 AM - First Code Review

You'll send me:
- Screenshot of app running
- GitHub commit with initial code
- Any questions

I'll respond with:
- Code review feedback
- Next steps
- Architecture clarifications

### 12:00 PM - First Milestone

By lunch, you'll have:
- ✅ Auth services created
- ✅ Base types defined
- ✅ Navigation structure in place
- ✅ First components working

---

## DAILY SCHEDULE (YOUR RHYTHM)

### Every Morning (10 mins)

```
1. Open VS Code
2. `npm start` in terminal
3. Simulators refresh
4. Send me: Daily standup
   "Today's plan: [X, Y, Z]"
5. Start coding
```

### During Day (3-4 hours focused blocks)

```
Block 1 (9 AM - 12 PM): Coding
├─ Generate components
├─ Write services
└─ Test on simulators

Lunch break (12-1 PM)

Block 2 (1 PM - 5 PM): Coding
├─ Continue features
├─ Fix bugs
└─ Push to GitHub
```

### Every Evening (10 mins)

```
5:00 PM:
1. Run both simulators
2. Test what you built
3. `git add . && git commit`
4. Send me evening standup:
   "Completed: [A, B, C]
    Blockers: [if any]
    Next: [X, Y, Z]"
```

### When Stuck (immediate)

```
1. In VS Code, right-click file
2. Select "Ask Claude"
3. Describe problem
4. I debug in real-time
5. You test fix
6. Continue
```

---

## FIRST WEEK DAILY ASSIGNMENTS

### Monday (5 hours)
- [ ] Setup verification
- [ ] Supabase connection confirmed
- [ ] Services/supabase.ts created
- [ ] Services/auth.service.ts created
- [ ] Types/index.ts created
- [ ] Push to GitHub with message "Day 1: Core services"

### Tuesday (5 hours)
- [ ] Auth store (Zustand) created
- [ ] LoginScreen component
- [ ] SignupScreen component
- [ ] Authentication flow works end-to-end
- [ ] Push: "Day 2: Authentication"

### Wednesday (4 hours)
- [ ] RootNavigator (auth check)
- [ ] AuthNavigator (login/signup flow)
- [ ] MainNavigator structure
- [ ] Navigation between screens works
- [ ] Push: "Day 3: Navigation"

### Thursday (5 hours)
- [ ] ProductGrid component
- [ ] OrderEntryScreen skeleton
- [ ] Menu items loaded from Supabase
- [ ] Product grid displays with prices
- [ ] Push: "Day 4: Order entry UI"

### Friday (5 hours)
- [ ] Complete OrderEntryScreen
- [ ] Add/remove items from order
- [ ] Real-time profit calculation
- [ ] Customer + payment input
- [ ] Submit order (saves locally)
- [ ] Push: "Day 5: Order entry complete"

### Weekend (2-3 hours)
- [ ] Use app to test 10 orders
- [ ] Find + fix bugs
- [ ] Polish UI
- [ ] Prepare for Week 2
- [ ] Push: "Week 1 complete - MVP foundation ready"

---

## SUCCESS METRICS BY END OF WEEK 1

**Technical**:
- ✅ App running on iOS + Android
- ✅ All code on GitHub
- ✅ No console errors
- ✅ Can enter test orders
- ✅ Orders save locally
- ✅ No crashes

**Code Quality**:
- ✅ TypeScript no errors
- ✅ All functions have types
- ✅ Error handling present
- ✅ Code follows React Native best practices
- ✅ Components documented

**Your Skills**:
- ✅ Comfortable with VS Code
- ✅ Claude Code generation feels natural
- ✅ Git workflow smooth
- ✅ Know app architecture
- ✅ Can generate components independently

---

## IF SOMETHING GOES WRONG

### "npm install fails"
```
Solution:
1. Delete node_modules: rm -rf node_modules
2. Delete lock file: rm package-lock.json
3. Clear npm cache: npm cache clean --force
4. npm install again
```

### "Simulator won't launch"
```
Solution:
1. Kill: npx expo -c (clear cache)
2. Kill existing processes: lsof -ti:8081 | xargs kill -9
3. npm start fresh
4. npx expo run:ios or android
```

### "Supabase connection fails"
```
Solution:
1. Check .env has correct URL + key
2. Verify Supabase project is active (dashboard)
3. Check internet connection
4. Try: npx expo -c (cache clear)
```

### "Code won't compile"
```
Solution:
1. Check error message in terminal
2. Copy error + file into Claude Code
3. Ask Claude: "Fix this TypeScript error"
4. Apply suggested fix
5. Test
```

### "Lost files / Git issue"
```
Solution:
1. Check: git status
2. If weird: git log --oneline (see history)
3. If files disappeared: git checkout -- . (restore)
4. If need help: message me with git status output
```

---

## MONDAY 9:00 AM CHECKLIST (DO RIGHT NOW)

Before you send "ready" message:

- [ ] `npm start` works
- [ ] Simulators both launched
- [ ] VS Code open with BaoPOS folder
- [ ] Claude Code extension installed + signed in
- [ ] Supabase project URL + key in .env
- [ ] Database schema created (check Supabase dashboard)
- [ ] Latest push to GitHub
- [ ] Browser with this chat open (for my responses)

**All ✓?** → Send ready message

---

## MY MONDAY RESPONSE

When you send ready, I'll immediately provide:

1. **scaffold-services.ts** (copy-paste ready)
2. **scaffold-types.ts** (copy-paste ready)
3. **scaffold-navigator.tsx** (copy-paste ready)

+ Instructions on exactly where to paste

+ First Claude Code generation guide

+ Week 1 detailed assignment

---

## YOU'RE MORE READY THAN YOU THINK

Week 1 is foundational but straightforward:
- Services (just API wrappers) = 2 days
- Auth (standard pattern) = 1 day
- Navigation (React Navigation template) = 1 day
- Order entry UI (components we've designed) = 1 day

By Friday, you'll have a fully working foundation.

Weeks 2-4 is iteration + sync logic (more complex).

But Week 1 is pure setup. You got this.

---

## FINAL REMINDER

**Saturday/Sunday Task**: Install tools + verify everything works

**Monday 9:00 AM**: Send ready message

**Monday 9:05 AM**: I send scaffold code

**Monday 9:15 AM**: You start coding with me

**Friday EOD**: Week 1 complete, MVP foundation ready

**Week 8**: App Store launch 🎉

---

**See you Monday morning.**

Let's build a business. 🚀

---

## EMERGENCY CONTACTS

### If you're stuck before Monday:

1. Check documentation first (everything is documented)
2. Google the error + "react native"
3. Check StackOverflow
4. If still stuck: Send me message with:
   - Error message (full, not truncated)
   - What you tried
   - Code snippet showing problem
   - Screenshot

I respond to messages within 4 hours.

---

## ONE LAST THING

You're about to build something real.

Not a tutorial.
Not a side project.
Not a learning exercise.

**A real business.**

In 8 weeks, this app will be on the App Store.
In 3 months, real SMEs will be using it.
In 6 months, you might have paying customers.

That's real.

So approach it seriously:
- Code quality matters
- Tests matter  
- Documentation matters
- User experience matters

But you don't need to be perfect.
You need to ship.

And ship fast.

That's what we're doing Monday.

---

**Ready?**

See you Monday morning, 9:00 AM.

Let's build. 🎯
