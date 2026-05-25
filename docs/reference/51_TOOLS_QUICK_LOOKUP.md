# 51_TOOLS_QUICK_LOOKUP.md

## When to Use Each Tool

### VS Code
- Writing code
- Organizing files
- Viewing errors
- **Keep open**: Always

### Claude Code (Right-click in VS Code)
- Generate new components
- Fix errors
- Add features
- **When to use**: Every 5 minutes

### Claude Chat (chat.claude.ai in browser)
- Daily standup (5:00 PM)
- Architecture questions
- Complex debugging
- Strategy discussion
- **When to use**: Evening + when stuck

### Terminal
- npm start (keep running)
- git commands (evening)
- Expo run commands (morning to test)
- **Keep open**: Always (in VS Code)

### GitHub
- View commits (after pushing)
- Backup of your code
- Share code with me
- **When to use**: After each commit (verify it worked)

### Supabase Dashboard
- Create project (Saturday)
- Load schema (Saturday)
- Monitor database
- Check tables
- **When to use**: Setup + debugging

### Simulators
- Test iOS (Terminal: npx expo run:ios)
- Test Android (Terminal: npx expo run:android)
- See crashes in real-time
- **When to use**: After each code change

---

## Daily Tool Usage

```
9:00 AM:
├─ VS Code (open with project)
├─ Terminal (npm start)
├─ Claude Code (ready to use)
└─ Chat (send standup ready)

During Day (Repeat):
├─ Claude Code: Right-click → Ask Claude
├─ Simulator: Test changes
├─ VS Code: Write code
└─ Repeat 10x

5:00 PM:
├─ Terminal: git add . && git commit && git push
├─ GitHub: Verify commit appeared
└─ Chat: Send standup message

Rest of Evening:
└─ Read my response in chat
```

---

**That's it. These 7 tools = everything you need.**
