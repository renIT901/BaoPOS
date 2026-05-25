# 50_COMMAND_REFERENCE.md

## Quick Command Reference (One Page)

### NPM Commands

```bash
npm install              # Install dependencies
npm start               # Start Expo dev server (keep running)
npm test               # Run tests
npm run lint           # Check code style
npm cache clean --force # Clear npm cache if broken
```

### Expo Commands

```bash
npx expo run:ios       # Launch iOS simulator
npx expo run:android   # Launch Android emulator
npx expo -c            # Clear cache (if things break)
```

### Git Commands

```bash
git status             # See what changed
git add .             # Stage all changes
git commit -m "msg"   # Commit with message
git push origin main  # Push to GitHub
git log --oneline -10 # See last 10 commits
git show HEAD         # See latest change
git remote -v         # Check remote URL
```

### Useful Combos

```bash
# Daily save at end of day
git add . && git commit -m "Day X: [message]" && git push origin main

# One command, three actions done
```

### When Things Break

```bash
# npm install fails
rm -rf node_modules && npm cache clean --force && npm install

# Simulator won't launch
killall Simulator  # Kill existing
npx expo -c        # Clear cache
npx expo run:ios   # Try again

# Git push fails
git remote -v      # Check if remote exists
# If not: git remote add origin https://github.com/renIT901/BaoPOS.git
git push origin main  # Try again
```

---

**That's 90% of what you'll use. Keep this open.**
