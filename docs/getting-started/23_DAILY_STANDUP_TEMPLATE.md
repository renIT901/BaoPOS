# 23_DAILY_STANDUP_TEMPLATE.md

## Daily Standup Template

**Send this EVERY EVENING at 5:00 PM**

---

## Copy-Paste Template

```
Day X Standup:

COMPLETED TODAY:
✓ [What you built today]
✓ [Second thing you built]
✓ [Third thing if applicable]

IN PROGRESS:
→ [What you're working on next]

BLOCKERS:
[If any, describe briefly - or "None"]

NEXT STEPS:
[What you'll build tomorrow]

CODE:
Commit: [Your commit message or hash]
Repo: https://github.com/renIT901/BaoPOS
Lines added: [approximately how many lines]

TESTING:
Simulators: [iOS/Android - both working]
No crashes: [Yes/No]
Major bugs: [If any]

QUESTIONS:
[Any architecture or design questions]
```

---

## Real Examples

### Day 1 Example

```
Day 1 Standup:

COMPLETED TODAY:
✓ Created Supabase connection service
✓ Created auth store with Zustand
✓ Defined all TypeScript types (User, Order, MenuItem, etc.)

IN PROGRESS:
→ LoginScreen component

BLOCKERS:
None

NEXT STEPS:
LoginScreen tomorrow, SignupScreen Wednesday

CODE:
Commit: Initial setup: auth service, types, Supabase
Repo: https://github.com/renIT901/BaoPOS
Lines added: 250

TESTING:
Simulators: Both working
No crashes: Yes
Major bugs: None

QUESTIONS:
Should I add password validation in service or component?
```

### Day 3 Example

```
Day 3 Standup:

COMPLETED TODAY:
✓ RootNavigator (auth check)
✓ AuthNavigator (login/signup flow)
✓ MainNavigator (bottom tabs)
✓ Navigation between all screens working

IN PROGRESS:
→ OrderEntryScreen product grid

BLOCKERS:
React Navigation types were confusing but resolved

NEXT STEPS:
OrderEntryScreen product grid (Thursday)
Order summary card (Friday)

CODE:
Commit: Day 3: Navigation setup complete
Repo: https://github.com/renIT901/BaoPOS
Lines added: 180

TESTING:
Simulators: Both working
No crashes: Yes
Major bugs: None

QUESTIONS:
None
```

---

## What I'll Respond With

I'll review your standup and:
1. **Code review** - any issues with approach
2. **Suggestions** - optimizations or improvements
3. **Tomorrow's assignment** - what to focus on next
4. **Architecture clarification** - if needed

---

## Keep It Simple

- **COMPLETED**: What you shipped today
- **IN PROGRESS**: What you're on now
- **BLOCKERS**: Problems you hit
- **NEXT**: What's tomorrow
- **CODE**: Commit details
- **TESTING**: App status

That's it. ~5 minutes to write, super valuable feedback.

---

**Send every evening at 5:00 PM → Get code review same night**
