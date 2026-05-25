# BaoPOS: Complete Capability Blueprint & Claude Code Integration Guide

**Your repo**: https://github.com/renIT901/BaoPOS  
**Start date**: Monday, May 27, 2026  
**Your commitment**: 15-20 hrs/week  
**MVP timeline**: 8 weeks to App Store

---

## PART 1: FULL APP CAPABILITIES

### MVP Phase (Weeks 1-4): Core Features

**Order Management**:
- ✅ Product grid (tap to select + qty adjust)
- ✅ Real-time order composition (see items + qty as you add)
- ✅ Auto-calculate profit per item instantly
- ✅ Order summary (subtotal, cost, profit, margin %)
- ✅ Customer name tracking (autocomplete from history)
- ✅ Payment method selection (Cash, GCash, COD, Card, Bank Transfer)
- ✅ Order notes (delivery status, special requests, dine-in/takeout)
- ✅ One-tap order submit (saves locally instantly)

**Data Management**:
- ✅ Offline-first (works 100% without internet)
- ✅ Local SQLite database (WatermelonDB)
- ✅ Queue orders when offline
- ✅ Auto-sync to Supabase when online
- ✅ Real-time updates across devices
- ✅ Conflict resolution (last-write-wins)

**Dashboard & Reporting**:
- ✅ Daily summary (big numbers: orders, revenue, cost, profit)
- ✅ Revenue chart by payment method (pie/bar chart)
- ✅ Top 5 items by quantity + profit
- ✅ Payment breakdown (GCash vs Cash vs COD)
- ✅ Channel tracking (walkin, instagram, online, delivery, phone)
- ✅ Timestamp of last sync visible
- ✅ Sync status indicator (green = synced, yellow = syncing, red = queued)

**Settings & Configuration**:
- ✅ Menu item management (add/edit/delete items)
- ✅ Set item costs + selling prices
- ✅ Enable/disable items
- ✅ Store/business info (name, phone, timezone)
- ✅ User logout
- ✅ Version info

---

### Phase 2 (Weeks 5-8 → Post-Launch): Growth Features

**Inventory Tracking**:
- ✅ Ingredient master list (beef, chicken, tortillas, etc.)
- ✅ Auto-deduct inventory when order placed
- ✅ Low-stock alerts ("Beef below 10 pcs")
- ✅ Manual inventory adjustments (waste, restock, correction)
- ✅ Inventory value tracking (total cost on hand)
- ✅ Reorder level configuration per ingredient

**Customer Profiles** (Optional Phase 2):
- ✅ Auto-create customer on first order
- ✅ Track repeat buyer history (how many orders, total spend)
- ✅ Favorite items per customer
- ✅ Quick-reorder (one tap to repeat last order)
- ✅ Customer contact (name, phone, notes/allergies)

**Analytics Dashboard**:
- ✅ Revenue trend line (daily/weekly/monthly)
- ✅ Top 10 items by revenue + by quantity
- ✅ Top 10 customers by order count + by total spend
- ✅ Profit margin per item
- ✅ Staff performance (if team)
- ✅ Export to CSV

---

### Phase 3 (Weeks 9-12 → Post-MVP): Scale Features

**Loyalty Program**:
- ✅ Points system (1 peso = 1 point)
- ✅ Reward tiers (100 pts = discount)
- ✅ Percentage discount for repeat customers
- ✅ Birthday bonus points
- ✅ QR code scanning at checkout

**Integrations**:
- ✅ GCash payment link generation
- ✅ Delivery app API sync (GrabFood, FoodPanda, Shopee)
- ✅ Email/SMS notifications
- ✅ Accounting software export (QuickBooks format)

**Advanced**:
- ✅ Multi-location support (multiple outlets)
- ✅ Team management (staff roles, permissions, access logs)
- ✅ Kitchen Display System (KDS) - large screen in kitchen
- ✅ Table management (for dine-in tracking)
- ✅ Quality feedback (customer ratings per order)
- ✅ AI recommendations (forecasting, pricing optimization)

---

### What's NOT in MVP (Don't Build Yet)

❌ Mobile app customization (themes, colors) — focus on function
❌ Advanced permissions — just owner + basic staff later
❌ Multiple currencies — PHP only for now
❌ Complex recipes — single cost per item for MVP
❌ Advanced accounting — basic export only
❌ White-label resale — save for Year 2
❌ Mobile notifications — add in Phase 2
❌ Real-time kitchen orders — Phase 3+

---

## PART 2: CLAUDE CODE SETUP & WORKFLOW

### What is Claude Code?

Claude Code is Claude's native code assistant in your IDE. It allows:
- Write code directly in your editor (not just in chat)
- Run terminal commands
- Create/edit files instantly
- See real-time errors
- Test immediately

**VS Code users**: Native integration via Extension  
**JetBrains (WebStorm, IntelliJ)**: Same integration  
**Other IDEs**: Still works via browser-based Claude

---

### Option A: VS Code (RECOMMENDED FOR YOU)

**Why VS Code?**
- ✅ Lightest weight for React Native
- ✅ Best Expo integration
- ✅ Claude Code extension works great
- ✅ Fastest iteration
- ✅ Free

**Setup (5 minutes)**:

```bash
# 1. Install VS Code
# Download from https://code.visualstudio.com/

# 2. Install Claude Code extension
# VS Code → Extensions → Search "Claude Code" → Install

# 3. Sign into Claude in extension
# Claude icon in sidebar → Sign in with Anthropic account

# 4. Open your project
code ~/path/to/BaoPOS

# 5. Create new file with Claude
# Cmd+Shift+P → "Claude: Create file" → Name it
```

**In VS Code, you can now**:
- Right-click → "Ask Claude"
- Cmd+Shift+P → "Claude: Generate"
- Type `/code` to trigger code generation
- Claude writes code directly into your editor
- You review, test, commit

---

### Option B: WebStorm (SECONDARY - IF YOU PREFER JetBrains)

**Why WebStorm?**
- ✅ Best for React Native after VS Code
- ✅ Better debugging
- ✅ Project-aware
- ✅ Paid ($15/mo or free for open source)

**Setup**:

```bash
# 1. Download WebStorm
# https://www.jetbrains.com/webstorm/

# 2. Install Claude plugin
# Preferences → Plugins → Search "Claude" → Install

# 3. Sign into Claude
# Tools → Claude → Sign in

# 4. Open your project
# File → Open → ~/BaoPOS
```

**In WebStorm**:
- Right-click on file → "Ask Claude"
- Create new file → Select Claude template
- Cmd+K → Code generation
- Full IDE integration with debugging

---

### Option C: Terminal + VS Code (FLEXIBLE)

**If you want to code in your editor but chat with me in browser**:

```bash
# 1. Use VS Code for writing code
code ~/BaoPOS

# 2. Use Browser Claude in parallel
# Keep chat.claude.ai open while coding

# 3. When you want code from me:
#    → Copy-paste your code into chat
#    → I review + generate improvements
#    → You copy back into VS Code

# 4. Run in terminal (adjacent to VS Code)
npm start
```

This is the **most flexible** approach if you like context switching.

---

## PART 3: RECOMMENDED WORKFLOW FOR MONDAY

### Your Daily Loop (15-20 hrs/week)

```
Morning (10 mins):
├─ Open VS Code
├─ Open Claude Code (extension)
├─ Send me standup message:
│  ├─ What you did yesterday
│  ├─ What you're doing today
│  ├─ Any blockers
│  └─ Code snippets if stuck
└─ Start coding

Midday (5 mins):
├─ Test on iOS simulator / Android emulator
├─ Push to GitHub
└─ Note any issues

Evening (5 mins):
├─ Review my code suggestions
├─ Copy into your editor
├─ Test + commit
└─ Document progress

As needed (30 mins when stuck):
├─ Paste error + code into chat
├─ I debug in real-time
├─ You test fix
└─ Move on
```

---

## PART 4: THREE WAYS TO USE CLAUDE FOR CODING

### Method 1: CLAUDE CODE (In your IDE) - EASIEST

**Best for**: Writing code together in real-time

```
You: Open VS Code → Right-click → Ask Claude
Claude: "Write ProductGrid component"
Claude Code: Generates full component
You: Review → Test → Commit
```

**Pros**: 
- No copy-paste
- Instant feedback
- See errors in real-time
- Integrated debugging

**Cons**:
- Requires extension setup
- Limited context if conversation gets long

---

### Method 2: CHAT + MANUAL COPY (What we've been doing) - MOST COMMON

**Best for**: Complex discussions + code generation

```
You: Send standup + error screenshot
Me: "Here's the fix:"
Me: [code block with solution]
You: Copy into VS Code
You: Test + commit
```

**Pros**:
- Detailed explanations
- Can discuss architecture
- Full conversation history
- Works with long context

**Cons**:
- Manual copy-paste
- Slower iteration

---

### Method 3: GIT + PATCH (Advanced) - OPTIONAL

**Best for**: When you want exact code diffs**

```
You: Push broken code to GitHub
You: Send me GitHub link + error
Me: "Here's the fix (apply this patch):"
Me: [git patch or file diff]
You: Apply patch → Test
```

**Pros**:
- Exact line-by-line fixes
- Can see exact changes
- Great for debugging

**Cons**:
- Requires Git knowledge
- Slower than other methods

---

## PART 5: YOUR SETUP (STEP-BY-STEP FOR MONDAY)

### 3 Hours to Be Ready (Saturday/Sunday)

**Step 1: Install Development Tools (45 mins)**

```bash
# 1. Install Node.js (if not already)
# https://nodejs.org/ → Download LTS

# 2. Install VS Code (if not already)
# https://code.visualstudio.com/

# 3. Install Xcode (for iOS simulator)
# Mac App Store → Xcode
# This takes 30 mins to download

# 4. Install Android Studio (for Android emulator)
# https://developer.android.com/studio
# This takes 20 mins
```

**Step 2: Clone Your Repo & Install (30 mins)**

```bash
# In terminal:
cd ~/projects (or wherever you want)
git clone https://github.com/renIT901/BaoPOS
cd BaoPOS

# Install dependencies
npm install

# This takes 5-10 mins

# Verify it works
npm start
# Should show Expo dev menu
```

**Step 3: Start Simulators (45 mins)**

```bash
# Terminal 1: Keep npm start running
npm start

# Terminal 2: Start iOS simulator
npx expo run:ios

# Terminal 3 (if building Android):
npx expo run:android
```

You'll see the app running on both simulators. Perfect!

**Step 4: Claude Code Setup (30 mins)**

```
1. Open VS Code
2. Extensions → Search "Claude Code"
3. Install official extension
4. Sign into your Anthropic account
5. Open project: code ~/projects/BaoPOS
6. Right-click a file → "Ask Claude"
7. Test by generating a simple component
```

**Done!** You're ready for Monday.

---

## PART 6: MONDAY SCHEDULE (YOUR FIRST DAY)

### Week 1, Day 1 (Monday)

**9:00-9:30 AM**: Setup verification
```bash
# 1. Confirm both simulators work
npm start
npx expo run:ios
npx expo run:android

# 2. Send me screenshot of app running
# 3. Confirm Claude Code working
```

**9:30-10:00 AM**: Create Supabase project
```bash
# 1. Go to supabase.com
# 2. Create project "baoPOS"
# 3. Create database
# 4. Enable Auth (email/password)
# 5. Enable Realtime
# 6. Copy project URL + anon key
# 7. Create .env file in your project:
cat > .env << EOF
EXPO_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=xxx
EOF
```

**10:00 AM-12:00 PM**: Database schema
```bash
# 1. Go to Supabase SQL editor
# 2. Copy-paste schema from WEEK_BY_WEEK_TECHNICAL_ROADMAP.md
# 3. Execute all SQL
# 4. Verify tables created: users, orders, items, customers, etc.
```

**12:00-1:00 PM**: Create folder structure
```bash
mkdir -p app/{components,screens/{auth,orders,dashboard,settings},services,store,hooks,types,navigation,utils}
```

**1:00-5:00 PM**: Start with services
```
1. Create services/supabase.ts (initialize Supabase client)
2. Create services/auth.service.ts (signup/login)
3. Create types/index.ts (all TypeScript types)
4. Test auth service works
5. Push to GitHub
```

**5:00 PM**: Send standup

```
"Day 1 Complete:
- Setup: VS Code + simulators ✓
- Supabase: Project created + schema loaded ✓
- Code: services + types started ✓
- Blockers: None
- Next: Auth screen tomorrow"
```

---

## PART 7: WEEK 1 DETAILED SCHEDULE

### Day 1 (Mon): Setup (5 hours)
- [ ] Verify dev environment
- [ ] Create Supabase project
- [ ] Load database schema
- [ ] Initialize folder structure
- [ ] Create base services

### Day 2 (Tue): Auth Foundation (5 hours)
- [ ] Create auth store (Zustand)
- [ ] Create LoginScreen
- [ ] Create SignupScreen
- [ ] Auth services complete
- [ ] Test signup + login works

### Day 3 (Wed): Navigation (4 hours)
- [ ] RootNavigator (auth check)
- [ ] AuthNavigator
- [ ] MainNavigator (tabs)
- [ ] Navigate between screens
- [ ] Test full nav flow

### Day 4 (Thu): Product Grid (5 hours)
- [ ] ProductGrid component
- [ ] OrderEntryScreen skeleton
- [ ] Fetch menu items from Supabase
- [ ] Product grid displays
- [ ] Qty selector works

### Day 5 (Fri): Order Entry Core (5 hours)
- [ ] Complete OrderEntryScreen
- [ ] Add items to order
- [ ] Calculate profit instantly
- [ ] Customer name input
- [ ] Payment method selector
- [ ] Submit order (save locally)

### Weekend: Test + Iterate (2-3 hours)
- [ ] Use app to enter 10 test orders
- [ ] Fix any bugs
- [ ] Polish UI
- [ ] Prepare for Week 2

---

## PART 8: IDE INTEGRATION EXAMPLES

### Example 1: Generate Component with Claude Code

**In VS Code**:
```
1. Right-click app/components → "Ask Claude"
2. Type: "Generate ProductGrid component for selecting menu items with quantity"
3. Claude Code opens
4. Generates complete component
5. Review in preview pane
6. Accept → Creates file
7. You see it in editor
8. Test immediately: npm start
```

**vs. Manual chat copy-paste**:
```
1. Type in chat.claude.ai
2. Copy-paste response
3. Open VS Code manually
4. Create file
5. Paste code
6. Test
```

Claude Code = **3x faster**

---

### Example 2: Debug React Error

**With Claude Code**:
```
Error: "Cannot read property 'map' of undefined"

1. In VS Code, highlight error stack trace
2. Right-click → "Ask Claude" → "Fix this error"
3. Claude sees context (file + error)
4. Suggests exact line fix
5. Accept fix
6. Test: npm start
7. Error gone ✓
```

**vs. Manual debugging**:
```
1. Copy error into chat
2. Show code manually
3. Wait for response
4. Apply manually
5. Test
```

Claude Code = **direct feedback**

---

### Example 3: Write Services Together

**Iterative with Claude Code**:
```
You: "Generate Supabase auth service"
Claude Code: [generates auth.service.ts]

You: Right-click → "Ask Claude" → "Add password reset function"
Claude Code: [adds function to same file]

You: "Add error handling"
Claude Code: [enhances error handling]

All in one file, all in VS Code, real-time preview
```

**vs. Chat**:
```
You: Generate full auth service
Me: [long response]
You: Copy
You: I want password reset
Me: [another response]
You: Copy
```

Claude Code = **continuous iteration**

---

## PART 9: MOVING CONVERSATION TO CLAUDE CODE

### When to Use Claude Code

**USE Claude Code when**:
- Generating new components
- Writing service functions
- Creating screens
- Debugging specific files
- Applying patches
- Need instant visual feedback

**USE chat when**:
- Discussing architecture
- Asking "how should I approach X?"
- Need long explanations
- Reviewing code conceptually
- Planning next week
- Blockers or complex debugging

### Linking Chat & Code

**You can do both simultaneously**:

```
VS Code (Claude Code):
├─ Generate components
├─ Write services
└─ Quick fixes

Browser Chat (claude.ai):
├─ Ask architecture questions
├─ Send standup messages
├─ Discuss business logic
└─ Plan next phase
```

Both are synced to me. Send standup in chat, code edits in Claude Code. I see both contexts.

---

## PART 10: YOUR SPECIFIC SETUP RECOMMENDATION

**For you (15-20 hrs/week, solo builder)**:

### Primary Workflow: VS Code + Claude Code

```
9:00 AM: Open VS Code + Claude Code
├─ Claude Code (extension) for code generation
├─ VS Code terminal for npm start
└─ Simulators running (iOS + Android)

When generating code:
├─ Right-click → Ask Claude → Generate component
├─ Review in VS Code
├─ Test on simulator (real-time)
└─ Commit to GitHub

When stuck:
├─ Paste error + code into VS Code Claude panel
├─ I debug in real-time
└─ You test fix immediately

5:00 PM: Send standup in browser chat
├─ What you did today
├─ What's next
├─ Any blockers
└─ GitHub commit hash
```

### Secondary: Browser Chat for Strategy

```
When you need:
├─ Architecture discussion
├─ Week planning
├─ Business strategy
└─ Complex debugging

Open chat.claude.ai in browser
├─ Share standalone context
├─ Discuss approach
├─ Plan next sprint
└─ Ask conceptual questions
```

---

## PART 11: MONDAY CHECKLIST (DO BEFORE 9 AM)

- [ ] Download & install VS Code
- [ ] Download & install Xcode (starts downloading Saturday)
- [ ] Download & install Android Studio
- [ ] Install Node.js
- [ ] Clone BaoPOS repo: `git clone https://github.com/renIT901/BaoPOS`
- [ ] `npm install` in repo
- [ ] Install Claude Code extension in VS Code
- [ ] Sign into Claude in VS Code
- [ ] Run `npm start` + verify app launches
- [ ] Create Supabase project
- [ ] Load database schema
- [ ] Create .env file with Supabase credentials

**Send me screenshot** when everything is running on simulators.

---

## PART 12: ANSWERS TO YOUR SPECIFIC QUESTIONS

### Q1: What are the full capabilities of the app?

**MVP (Weeks 1-8)**:
- ✅ Order entry in 30 seconds
- ✅ Real-time profit calculation
- ✅ Offline-first (works without internet)
- ✅ Auto-sync to cloud when online
- ✅ Daily dashboard with stats
- ✅ Payment method tracking
- ✅ Customer name history
- ✅ Menu management
- ✅ Settings + business info

**Phase 2 (Post-launch)**:
- ✅ Inventory tracking
- ✅ Customer repeat profiles
- ✅ Advanced analytics
- ✅ Revenue forecasting
- ✅ Staff management

**Phase 3 (6+ months out)**:
- ✅ Loyalty program
- ✅ Delivery API integration
- ✅ Multi-location
- ✅ Kitchen display system
- ✅ Email/SMS notifications

**See full list above** in PART 1.

---

### Q2: How do I start Claude Code assisted coding?

**Three steps**:
1. Install Claude Code extension in VS Code
2. Sign in with your Anthropic account
3. Right-click any file → "Ask Claude"

**Recommended approach**:
```
Right-click app/components/ProductGrid.tsx
→ Ask Claude
→ "Generate ProductGrid component"
→ Claude Code creates it
→ Review in editor
→ Test on simulator
```

Takes 2 minutes vs 10 minutes manually.

---

### Q3: Which IDE to use?

**Recommendation**: **VS Code (100%)**

Why:
- Lightest weight (Expo loves it)
- Fastest iteration
- Claude Code works perfectly
- Free
- Best for React Native
- Great debugging

**Commands**:
```bash
code ~/BaoPOS  # Open in VS Code
npm start      # Start Expo
npx expo run:ios  # iOS simulator
npx expo run:android  # Android emulator
```

WebStorm is secondary option if you prefer JetBrains.

---

### Q4: How to integrate Claude Code and transfer conversation there?

**You don't "transfer" — you use both simultaneously**:

```
Claude Code (for code):
├─ Generate components
├─ Create services
├─ Fix bugs in files
└─ Real-time testing

Browser Chat (for strategy):
├─ Discuss architecture
├─ Ask questions
├─ Get explanations
└─ Plan next sprint
```

**Same conversation context**:
- I see your GitHub commits
- I see your standup messages
- I see your Claude Code questions
- All connected to one "conversation" with you

**You can**:
- Generate code in Claude Code
- Ask follow-ups in browser chat
- I see all of it
- Seamless context

---

## PART 13: YOUR WEEK 1 VICTORY CONDITIONS

By Friday EOD, you'll have:

✅ Dev environment fully set up (VS Code + simulators)  
✅ Supabase project created + schema loaded  
✅ Auth working (signup/login/logout)  
✅ Navigation complete  
✅ Product grid displaying items  
✅ Basic order entry functioning  
✅ All code on GitHub  

**That's 80% of the hard part done.**

Weeks 2-4 are iteration + polish.

---

## PART 14: MY AVAILABILITY MONDAY

I'll be ready for you:

- **Morning (9:00-12:00)**: Setup verification + architecture review
- **Afternoon (1:00-5:00)**: Code generation + debugging
- **Evening (async)**: Standup review + feedback

Send standup anytime, I'll respond with code suggestions within 4 hours.

---

## FINAL: YOUR MONDAY START

**Saturday/Sunday**:
- [ ] Download tools (Node, VS Code, Xcode, Android Studio)
- [ ] Clone repo
- [ ] Install dependencies
- [ ] Verify simulators work

**Monday 9:00 AM**:
- [ ] Send "Ready to start. Everything works."
- [ ] I send Week 1 scaffold code
- [ ] You start coding

**Monday evening**:
- [ ] First standup
- [ ] First code review
- [ ] Week 1 planning confirmed

---

## ONE MORE THING

You asked about **transferring conversation to Claude Code**.

Here's the honest answer:

**You don't transfer. You create a dual-channel workflow**:

```
Channel 1: Claude Code (in VS Code)
├─ Generate code
├─ Get real-time feedback
├─ Test immediately
└─ Auto-commits

Channel 2: Chat (browser)
├─ Standup messages
├─ Architecture questions
├─ Weekly planning
└─ Strategy discussion

Both channels = One conversation with me
```

I see everything. You get the best of both:
- Code generation speed of Claude Code
- Strategy depth of chat

This is how professional solo builders work.

---

**You're more ready than you think.**

See you Monday. Let's build this. 🚀

---

## QUICK REFERENCE COMMANDS

```bash
# Development
npm start                    # Start Expo (press i for iOS, a for Android)
npx expo run:ios           # iOS simulator directly
npx expo run:android       # Android emulator directly
npm test                   # Run tests
npm run lint              # Check code style

# Git
git status                # See changes
git add .                 # Stage all
git commit -m "message"   # Commit
git push                  # Push to GitHub

# Supabase
# Go to https://supabase.com → Dashboard
# SQL Editor → Paste schema → Execute

# VS Code
Cmd+Shift+P              # Command palette
Cmd+Shift+P → Claude    # Access Claude Code
Right-click → Ask Claude # Generate code
```

**Monday 9:00 AM: Let's go! 🎯**
