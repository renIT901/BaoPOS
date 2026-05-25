# 34_TROUBLESHOOTING_GUIDE.md

## Common Problems & Quick Fixes

When something breaks during development, check here first.

---

## SETUP ISSUES (Saturday-Sunday)

### Issue: `node --version` says "command not found"

**Cause**: Node.js not installed or not in PATH

**Fix**:
```bash
# Mac:
brew install node
# Or download from nodejs.org

# Windows:
# Download installer from nodejs.org
# Restart terminal after install

# Verify:
node --version    # Should show v18+ or v20+
npm --version     # Should show v9+
```

---

### Issue: `npm install` fails with errors

**Cause**: Cache issues, network problems, or permission errors

**Fix**:
```bash
# Clear cache and reinstall
rm -rf node_modules
rm package-lock.json
npm cache clean --force
npm install

# If still fails on Mac:
sudo npm install --unsafe-perm

# If permission error:
sudo chown -R $(whoami) ~/.npm
npm install
```

---

### Issue: `git: command not found`

**Cause**: Git not installed

**Fix**:
```bash
# Mac:
xcode-select --install

# Windows:
# Download from https://git-scm.com/download/win

# Verify:
git --version    # Should show v2.x
```

---

### Issue: Can't clone GitHub repo

**Cause**: Authentication issues

**Fix**:
```bash
# Option 1: Use HTTPS (simpler)
git clone https://github.com/renIT901/BaoPOS

# Option 2: Configure git first
git config --global user.email "your-email@gmail.com"
git config --global user.name "Your Name"

# Then try clone again
```

---

## EXPO / REACT NATIVE ISSUES

### Issue: `npm start` shows errors and won't run

**Cause**: Port conflict, cache issues, or dependency problems

**Fix**:
```bash
# Clear Expo cache
npx expo -c

# Kill processes on port 8081
lsof -ti:8081 | xargs kill -9    # Mac/Linux

# Windows:
netstat -ano | findstr :8081
taskkill /PID <PID_NUMBER> /F

# Try again
npm start
```

---

### Issue: iOS Simulator won't launch

**Cause**: Xcode not installed, simulator issues

**Fix**:
```bash
# Kill existing simulators
killall Simulator

# Make sure Xcode is installed
xcode-select -p
# Should show: /Applications/Xcode.app/Contents/Developer

# If not, install:
xcode-select --install

# Try again
npx expo run:ios
```

---

### Issue: Android Emulator won't launch

**Cause**: Android Studio not configured properly

**Fix**:
```bash
# Option 1: Open Android Studio
# Tools → AVD Manager → Start emulator manually

# Option 2: Set ANDROID_HOME environment variable
# Mac (add to ~/.zshrc or ~/.bash_profile):
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools

# Windows:
# Set in System Environment Variables
# ANDROID_HOME = C:\Users\YourName\AppData\Local\Android\Sdk

# Restart terminal, then:
npx expo run:android
```

---

### Issue: App shows blank white screen on simulator

**Cause**: JavaScript errors, crashed bundler

**Fix**:
```bash
# Stop everything
# Ctrl+C in terminal

# Clear all caches
npx expo -c
rm -rf node_modules
npm install

# Restart
npm start
# Press 'r' to reload
```

---

## CODE / TYPESCRIPT ISSUES

### Issue: "Cannot read property 'X' of undefined"

**Cause**: Trying to access property of undefined object

**Fix**:
```typescript
// Bad:
const total = orders.totalRevenue  // crashes if orders is undefined

// Good (optional chaining):
const total = orders?.totalRevenue ?? 0

// Or check first:
if (orders && orders.totalRevenue) {
  const total = orders.totalRevenue
}
```

---

### Issue: TypeScript error "Type X is not assignable to Y"

**Cause**: Wrong types being used

**Fix**:
```typescript
// Right-click file in VS Code
// "Ask Claude" → "Fix this TypeScript error"
// Claude will suggest the correct type

// Common solution:
// Add proper interface:
interface Order {
  id: string
  totalRevenue: number
}

// Use it:
const order: Order = { id: '1', totalRevenue: 100 }
```

---

### Issue: "Module not found" error

**Cause**: Import path wrong or package not installed

**Fix**:
```bash
# If package missing:
npm install <package-name>

# If import path wrong:
# Check actual file location
# Update import to match
```

**Example**:
```typescript
// Bad:
import { Button } from '../../components/Button'  // path wrong

// Good (check actual location):
import { Button } from '../components/Button'
```

---

## SUPABASE ISSUES

### Issue: "Invalid API key" or auth fails

**Cause**: Wrong keys in .env file

**Fix**:
1. Go to Supabase dashboard
2. Settings → API
3. Copy correct **Project URL** and **anon key**
4. Update `.env`:
```
EXPO_PUBLIC_SUPABASE_URL=https://correct-url.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=correct-anon-key
```
5. Restart app: `npm start`

---

### Issue: "Cannot connect to Supabase"

**Cause**: Internet, wrong URL, or Supabase project paused

**Fix**:
```bash
# 1. Check internet
ping supabase.com

# 2. Verify Supabase project is active
# Go to https://supabase.com/dashboard
# Check project status (should be green)

# 3. Verify .env values match dashboard
# Copy URL and key again to be sure

# 4. Restart Expo
# Stop npm start (Ctrl+C)
# Start again: npm start
```

---

### Issue: Database queries return empty

**Cause**: Tables not created, or RLS (Row Level Security) blocking access

**Fix**:
1. Go to Supabase → Table Editor
2. Verify tables exist (orders, items, etc.)
3. If missing, re-run database schema from `30_WEEK_1_DETAILED_ROADMAP.md`
4. Check RLS policies:
   - Authentication → Policies
   - Should have policies allowing authenticated users

---

## GIT / GITHUB ISSUES

### Issue: `git push` fails with authentication error

**Cause**: GitHub credentials not configured

**Fix**:
```bash
# Option 1: Use Personal Access Token (recommended)
# 1. Go to GitHub → Settings → Developer settings → Personal access tokens
# 2. Generate new token (classic) with 'repo' scope
# 3. Copy token

# Use as password when prompted:
git push origin main
# Username: your-github-username
# Password: paste-token-here

# Option 2: Set up SSH (more secure)
ssh-keygen -t ed25519 -C "your-email@gmail.com"
# Add to GitHub: Settings → SSH and GPG keys
cat ~/.ssh/id_ed25519.pub  # Copy this
# Paste in GitHub
```

---

### Issue: `git push` says "rejected, non-fast-forward"

**Cause**: Remote has changes you don't have locally

**Fix**:
```bash
# Pull first
git pull origin main

# If conflicts, resolve them in VS Code
# Then commit again

git add .
git commit -m "Resolved conflicts"
git push origin main
```

---

### Issue: Accidentally committed .env file

**Cause**: .env should NEVER be in git

**Fix**:
```bash
# Remove from git but keep locally
git rm --cached .env

# Add to .gitignore (if not already)
echo ".env" >> .gitignore

# Commit
git add .gitignore
git commit -m "Remove .env from tracking"
git push origin main

# IMPORTANT: If you exposed real secrets:
# Go to Supabase → Reset your anon key
# Update local .env with new key
```

---

## CLAUDE CODE ISSUES

### Issue: Claude Code extension not loading

**Cause**: Extension not installed or VS Code needs restart

**Fix**:
1. Close VS Code completely
2. Open VS Code again
3. Click Extensions icon (sidebar)
4. Search "Claude Code"
5. Verify it's installed (says "Disable" not "Install")
6. If not installed, click Install

---

### Issue: Claude Code won't sign in

**Cause**: Authentication issues

**Fix**:
```
1. Click Claude icon in sidebar
2. Click "Sign Out" first
3. Close VS Code completely
4. Reopen VS Code
5. Click Claude icon
6. Click "Sign in with Anthropic"
7. Use same email as your Claude.ai account
8. Verify "Connected" shows
```

---

### Issue: Claude Code generates wrong code

**Cause**: Lack of context or vague request

**Fix**:
- Be more specific in your request
- Reference specific files
- Provide example of what you want
- Try smaller, focused requests

**Example**:
```
Bad: "Make this better"

Good: "In OrderEntryScreen.tsx, add validation 
that requires at least one item. Show error toast 
if no items added when submit pressed."
```

---

## PERFORMANCE ISSUES

### Issue: App is very slow

**Cause**: Too many re-renders, memory leaks

**Fix**:
- Use `useMemo` for expensive calculations
- Use `useCallback` for functions passed as props
- Add `key` prop to list items
- Avoid creating objects in render

**Example**:
```typescript
// Bad (recreates every render):
<Component data={{ id: 1, name: 'test' }} />

// Good (memoize):
const data = useMemo(() => ({ id: 1, name: 'test' }), [])
<Component data={data} />
```

---

### Issue: Simulator very slow

**Cause**: Memory/CPU limits

**Fix**:
```bash
# Restart simulator
killall Simulator
npx expo run:ios

# Or use real device:
# 1. Install Expo Go on phone
# 2. Connect to same WiFi as computer
# 3. Scan QR code from npm start
```

---

## QUICK FIX CHECKLIST

When something breaks, try in this order:

```
1. ☐ Save your code (Cmd+S / Ctrl+S)
2. ☐ Reload app (press 'r' in Expo terminal)
3. ☐ Stop and restart npm start (Ctrl+C, then npm start)
4. ☐ Clear Expo cache (npx expo -c)
5. ☐ Check terminal for errors
6. ☐ Check VS Code "Problems" tab for TypeScript errors
7. ☐ Restart simulator (killall Simulator)
8. ☐ Restart VS Code
9. ☐ Reinstall packages (rm -rf node_modules && npm install)
10. ☐ Ask Claude Code (right-click → Ask Claude)
11. ☐ Send detailed standup to browser chat
```

90% of issues fix at steps 1-5.

---

## WHEN ALL ELSE FAILS

### Get Help from Me

**In browser chat**, send:
```
🆘 Stuck on issue:

ERROR MESSAGE:
[Paste full error from terminal]

WHAT I TRIED:
[List what you attempted]

CODE:
[Paste relevant code snippet]

FILES INVOLVED:
[List which files]

EXPECTED:
[What should happen]

ACTUAL:
[What's happening]
```

I'll respond within 30 minutes with solution.

---

## PREVENTION TIPS

### Save Often
- Cmd+S / Ctrl+S after every change
- Auto-save in VS Code: File → Auto Save

### Commit Frequently
- Commit working code every hour
- Easy to roll back if something breaks

### Test Incrementally
- Test on simulator after every change
- Catch errors early, not at end of day

### Read Error Messages
- Don't panic, read carefully
- Error tells you exactly what's wrong
- Line number + file = where to look

### Use TypeScript
- Catches errors before runtime
- Hover over variables to see types
- Trust the red squiggly lines

---

**Most errors are 5-minute fixes. Don't get frustrated. Try fixes systematically.**

**See you Monday 9:00 AM! 🚀**
