# 22_GITHUB_WORKFLOW.md

## Daily Git Workflow

### Every Evening (5:00 PM)

```bash
# 1. Check what changed
git status

# 2. Stage all changes
git add .

# 3. Commit with message
git commit -m "Day 1: Built auth service + types"

# 4. Push to GitHub
git push origin main

# 5. Verify on GitHub
# Open https://github.com/renIT901/BaoPOS
# See your new commit at top
```

### Commit Message Format

```
git commit -m "Day X: [What you built]"

Examples:
- "Day 1: Setup auth service, types, Supabase"
- "Day 2: LoginScreen + SignupScreen"
- "Day 3: Navigation between screens"
- "Day 4: ProductGrid component"
- "Day 5: Order entry + local save"
```

### Weekly Review

```bash
# See last 10 commits
git log --oneline -10

# See detailed changes
git show HEAD
```

### If Push Fails

```bash
# Check remote
git remote -v

# Should show:
# origin https://github.com/renIT901/BaoPOS.git

# If not set, add it:
git remote add origin https://github.com/renIT901/BaoPOS.git

# Try again
git push origin main
```

---

**Simple workflow: Add → Commit → Push → Done**
