# BaoPOS Monday Start: Quick Reference Card

**Date**: Monday, May 27, 2026, 9:00 AM  
**Duration**: 12 weeks to App Store  
**Tools**: Claude Code + GitHub + VS Code + Expo + Supabase

---

## SATURDAY-SUNDAY PREP (65 minutes total)

### Quick Checklist (Complete by Sunday Evening)

```
INSTALL (30 mins):
☐ Node.js (v18+)
☐ VS Code
☐ Git
☐ Xcode CLI (Mac: xcode-select --install)
☐ Android Studio (optional, or use emulator)

SETUP (20 mins):
☐ GitHub account + clone BaoPOS repo
☐ npm install (in BaoPOS folder)
☐ Create Supabase project

CONFIGURE (10 mins):
☐ Create .env file (add SUPABASE_URL + ANON_KEY)
☐ Load database schema in Supabase
☐ Test simulators (npm start + npx expo run:ios)

VERIFY (5 mins):
☐ VS Code opens with BaoPOS folder
☐ Claude Code extension installed + signed in
☐ GitHub: git status shows "On branch main"
☐ Terminal ready: npm start works
```

---

## MONDAY 9:00 AM WORKFLOW

### Exact Steps

```
9:00 AM:
├─ Open VS Code (with BaoPOS folder)
├─ Open Terminal: npm start (keep running)
├─ Open this chat (chat.claude.ai)
└─ Send: "Ready to start BaoPOS" message

9:05 AM:
├─ I send: Scaffold code (4 files to copy)
└─ I send: Day 1 assignment

9:15 AM:
├─ Copy scaffold files into correct folders
├─ Test: npm start (app reloads)
├─ Claude Code: Right-click → "Ask Claude"
└─ Start building

5:00 PM:
├─ git add .
├─ git commit -m "Day 1: [what you built]"
├─ git push origin main
└─ Send standup message in chat
```

---

## DAILY WORKFLOW (12 weeks)

### Every Morning

```
1. npm start (left running)
2. Send standup in chat (what you'll build today)
3. Claude Code: Generate/fix code
4. Test on simulators
```

### Every Evening

```
1. Test app on both simulators (no crashes)
2. git add . && git commit -m "Day X: [feature]"
3. git push origin main
4. Send standup: what done, what's next
5. Sleep
```

### Key Commands

```bash
# Run app
npm start

# Test iOS
npx expo run:ios

# Test Android
npx expo run:android

# Save code
git add .
git commit -m "message"
git push origin main

# See history
git log --oneline
```

---

## CLAUDE CODE: 3 WAYS TO USE IT

### Way 1: Generate New Code

**In VS Code**:
1. Right-click folder/file
2. "Ask Claude"
3. Describe what you want
4. Claude creates it
5. Accept → file made
6. Test

**Time**: 2 minutes

### Way 2: Fix an Error

**When app crashes**:
1. Copy error from terminal
2. Right-click file with error
3. "Ask Claude" → "Fix this error"
4. Paste error + code
5. Get fix
6. Test

**Time**: <2 minutes

### Way 3: Browser Chat for Complex Questions

**When Claude Code can't solve**:
1. Switch to chat.claude.ai
2. Send detailed question + error
3. Get explanation + solution
4. Apply fix

**Time**: 5 minutes

---

## TOOLS YOU'LL USE

| Tool | What For | When |
|------|----------|------|
| **VS Code** | Write code | All day |
| **Claude Code** | Generate code | Every 5 mins |
| **Claude Chat** | Daily standups | 5:00 PM daily |
| **Terminal** | Run commands | Constantly |
| **GitHub** | Save code | 5:00 PM daily |
| **Supabase** | Database | Setup + testing |
| **Simulators** | Test app | Throughout day |

---

## THE 4 SCREENS YOU'LL BUILD

### Week 1-2: Foundation
- Auth screens (login, signup)
- Navigation setup

### Week 3-4: Core Feature
- **Order Entry** (product grid, profit calc)
- Dashboard (stats, charts)

### Week 5-8: Polish & Launch
- Orders list
- Settings
- Bug fixes
- App Store launch

---

## DAILY STANDUP MESSAGE (Copy This)

Send every evening at 5:00 PM:

```
Day 1 Standup:

COMPLETED:
✓ [What you built]
✓ [What worked]

IN PROGRESS:
→ [What you're on next]

BLOCKERS:
[If any, describe briefly]

NEXT WEEK:
[What's coming]

Code: https://github.com/renIT901/BaoPOS/commits
Lines added: [X]
Tests passed: [yes/no]
Simulators: [iOS/Android working]
```

---

## FILE LOCATIONS (Bookmark These)

```
ALL DOCUMENTATION: /mnt/user-data/outputs/

Key files:
├─ COMPLETE_BUILD_GUIDE_CLAUDE_CODE.md (this guide)
├─ WEEK_BY_WEEK_TECHNICAL_ROADMAP.md (during build)
├─ REACT_NATIVE_COMPONENTS.md (component code)
├─ MODERN_UI_UX_DESIGN_SYSTEM.md (design system)
├─ APPLICATION_SPECIFICATION.md (feature spec)
└─ MVP_COST_BREAKDOWN.md (budget reference)

Your GitHub:
https://github.com/renIT901/BaoPOS

Your Chat:
https://chat.claude.ai
```

---

## TROUBLESHOOTING (Quick Fixes)

| Problem | Solution |
|---------|----------|
| `npm start` fails | `rm -rf node_modules && npm install` |
| Simulator won't launch | Kill: `killall Simulator`, restart |
| .env errors | Check SUPABASE_URL + ANON_KEY correct |
| Git push fails | Check: `git remote -v` shows origin |
| Claude Code won't sign in | Close VS Code, reopen, sign in again |
| App crashes on startup | Check internet, Supabase project active |

---

## WEEK-BY-WEEK DELIVERABLES

```
Week 1: Setup + Auth          → Can login/signup
Week 2: Navigation + UI        → Can navigate screens
Week 3: Order Entry            → Can enter orders in 30 sec
Week 4: Dashboard              → Can see daily stats
Week 5: Testing                → No major bugs
Week 6: App Store Assets       → Icons + screenshots ready
Week 7: Build Submission       → Apps submitted
Week 8: Launch 🎉              → Live on App Store

Weeks 9-12: Phase 2 (optional) → Inventory + customers
```

---

## SUCCESS METRICS

### By End of Week 1
- ✅ Auth working (signup/login)
- ✅ Can navigate 4 screens
- ✅ No console errors
- ✅ Daily commits to GitHub

### By End of Week 4 (MVP Done)
- ✅ Enter order in 30 seconds
- ✅ Offline-first works
- ✅ Dashboard shows live stats
- ✅ All code on GitHub

### By End of Week 8 (Launch)
- ✅ App on iOS App Store
- ✅ App on Google Play
- ✅ Zero major crashes
- ✅ Ready for customers

---

## INVESTMENT SUMMARY

### Time: 160 hours over 12 weeks
```
Week 1-2:  20 hrs (setup + auth)
Week 3-4:  20 hrs (core features)
Week 5:    15 hrs (testing)
Week 6-7:  20 hrs (polish + store)
Week 8:    10 hrs (launch)
────────────────────
MVP Total: 85 hours

Week 9-12: 20 hrs (optional Phase 2)
────────────────────
TOTAL:    160 hours
```

### Cost: ₱6,900 (minimum to launch)
```
Apple Dev account:  ₱5,500
Google Play:        ₱1,400
────────────────
TOTAL:              ₱6,900

Everything else is free (tools, hosting, design)
```

### Revenue Potential: ₱60,000+/month by Year 2
```
Year 1:  ₱100k-150k (invest phase)
Year 2:  ₱600k+ (scale phase)
Year 5:  ₱5M+ (if you keep building)

ROI: 16,600%+
```

---

## IMPORTANT: READ THESE FIRST (THIS WEEKEND)

1. **COMPLETE_BUILD_GUIDE_CLAUDE_CODE.md** (this file)
2. **MONDAY_STARTUP_GUIDE.md** (Claude Code setup details)
3. **APPLICATION_SPECIFICATION.md** (what you're building)

Then, bookmark for reference:
4. **WEEK_BY_WEEK_TECHNICAL_ROADMAP.md** (during Week 1-2)
5. **REACT_NATIVE_COMPONENTS.md** (component code examples)
6. **MODERN_UI_UX_DESIGN_SYSTEM.md** (design tokens + colors)

---

## MONDAY 9:00 AM CONFIRMATION

Send this message exactly:

```
Good morning! Ready to start BaoPOS.

Setup verified:
✓ All tools installed (Node, VS Code, Git)
✓ BaoPOS cloned, npm install done
✓ Supabase project created + schema loaded
✓ .env file configured
✓ Claude Code installed + signed in
✓ Simulators working (iOS + Android)
✓ GitHub ready (can push)

Ready for:
1. Scaffold code
2. Week 1 assignment
3. First Claude Code generation

Let's build! 🚀
```

I'll respond with:
- Scaffold code (copy-paste ready)
- Day 1-5 detailed instructions
- Claude Code workflow guide
- First standup template

---

## YOU'RE READY IF...

✅ All Saturday-Sunday prep done  
✅ All tools installed and working  
✅ GitHub shows your test commit  
✅ Supabase project has tables created  
✅ Simulators launch without errors  
✅ VS Code + Claude Code ready  
✅ You've read this card  

**If all ✅**: Send ready message at 9:00 AM Monday

**If any ❓**: Ask now before Monday

---

## REMEMBER

```
This is not a hobby project.
This is building a real business.

160 hours of focused work.
₱6,900 investment.
₱60,000+/month potential by Year 2.

You're not just learning.
You're building something people will pay for.

Let's go. 🚀
```

---

**Monday 9:00 AM: See you ready to build!**
