# 21_CLAUDE_CODE_HOW_TO.md

## Using Claude Code Daily

Claude Code is the AI coding assistant **inside VS Code**. You don't switch browsers - you generate code directly in your editor.

---

## 3 Ways to Use Claude Code

### Way 1: Generate New Code (Most Common - 2 mins)

**When**: You need a new component, service, or feature

**Steps**:
1. In VS Code, **right-click** on a folder or file
2. Select **"Ask Claude"**
3. Describe what you want:
   ```
   "Generate a ProductGrid component that displays menu items 
    in a 2-column grid. Each item shows name and price. 
    Tapping shows +/- buttons to adjust quantity."
   ```
4. Claude Code generates the component
5. Review in preview pane
6. Click **Accept** or **Modify**
7. File created in folder
8. Test immediately: `npm start` (app reloads)

**Time**: 2 minutes per component

---

### Way 2: Fix Errors (Quick - <2 mins)

**When**: Code is broken, you see an error

**Steps**:
1. Copy the error message from terminal
2. **Right-click** the file with the error
3. Select **"Ask Claude"** → "Fix this error"
4. Paste:
   ```
   Error: "Cannot read property 'map' of undefined"
   File: app/screens/OrderEntryScreen.tsx
   Line: 45
   ```
5. Claude sees the file + error
6. Suggests exact fix
7. Apply the change
8. Test: app reloads, error gone

**Time**: < 2 minutes per bug

---

### Way 3: Add Features (Medium - 3-5 mins)

**When**: You want to enhance existing code

**Steps**:
1. Click **Claude icon** in VS Code sidebar
2. Click on the file you want to modify (gives Claude context)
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

## Claude Code Keyboard Shortcuts

### Mac
```
Cmd+K              Open Claude Code chat
Cmd+Shift+P        Command palette → "Claude: Create file"
Right-click        Context menu → "Ask Claude"
```

### Windows
```
Ctrl+K             Open Claude Code chat
Ctrl+Shift+P       Command palette → "Claude: Create file"
Right-click        Context menu → "Ask Claude"
```

---

## Real Examples

### Example 1: Create New Service

**Request to Claude Code**:
```
"Create an auth service with these functions:
- signUp(email, password, businessName)
- signIn(email, password)  
- signOut()
- getSession()

Use Supabase client from services/supabase.ts"
```

**What happens**:
- Claude generates `services/auth.service.ts`
- All functions ready to use
- TypeScript types correct
- Error handling included

**Your job**: Copy in, test

---

### Example 2: Fix TypeScript Error

**Error in terminal**:
```
TypeError: Cannot read property 'totalRevenue' of undefined
File: app/screens/DashboardScreen.tsx:23
```

**Right-click DashboardScreen.tsx → Ask Claude**:
```
"Fix this TypeScript error"
```

**Claude responds**:
```typescript
// Change this:
const total = orders.totalRevenue

// To this:
const total = orders?.totalRevenue ?? 0
```

**Apply the change → Test → Done in 2 mins**

---

### Example 3: Add Feature to Screen

**Open OrderEntryScreen.tsx**:
**Click Claude icon → Ask**:
```
"Add a delete button to each item in the order. 
When tapped, remove the item from the order."
```

**Claude shows**:
```typescript
// Add to OrderItem component:
<TouchableOpacity 
  onPress={() => handleDeleteItem(item.id)}
  style={styles.deleteButton}
>
  <Text style={styles.deleteText}>×</Text>
</TouchableOpacity>

// Add to OrderEntryScreen:
const handleDeleteItem = (itemId: string) => {
  setOrderItems(prev => prev.filter(i => i.id !== itemId))
}
```

**You apply → Test → Feature added in 5 mins**

---

## When to Use Claude Code vs Browser Chat

### Use Claude Code (VS Code) When:
- Generating new components
- Fixing specific errors  
- Adding features to existing files
- Refactoring code
- Need fast turnaround (< 5 mins)
- Want to keep coding momentum

### Use Browser Chat (chat.claude.ai) When:
- Daily standup messages (5 PM)
- Architecture decisions
- Strategy discussions
- Complex multi-file changes
- Need detailed explanations
- Want to think through approach

---

## Daily Workflow with Claude Code

### Morning Routine (9:00 AM)

```
1. Open VS Code (with BaoPOS folder)
2. Open Terminal → npm start
3. Open Claude Code panel (sidebar)
4. Send standup in browser chat
5. Read my response (today's plan)
6. Start coding
```

### Throughout the Day

```
Every 5-15 minutes:
├─ Right-click → Ask Claude
├─ Generate component or fix bug
├─ Test on simulator
├─ Commit small changes
└─ Repeat

When stuck (>15 mins):
├─ Switch to browser chat
├─ Describe problem in detail
├─ Get architecture help
└─ Continue in VS Code
```

### Evening Routine (5:00 PM)

```
1. Test on both simulators (iOS + Android)
2. Open terminal
3. git add . && git commit -m "Day X: [feature]"
4. git push origin main
5. Send standup in browser chat
6. Read my code review
```

---

## Tips for Best Results

### 1. Be Specific in Requests

❌ **Bad**: "Make a screen"
✅ **Good**: "Create OrderEntryScreen that displays menu items in a 2-column grid with quantity selector"

❌ **Bad**: "Fix this"
✅ **Good**: "Fix this TypeScript error: Cannot read property 'map' of undefined on line 45"

### 2. Give Context

When asking about an existing file:
```
"In OrderEntryScreen.tsx, add validation that requires 
at least one item before allowing order submission. 
Show error message if no items added."
```

### 3. Ask for Tests

```
"Generate Button component AND a test file 
that verifies the button renders and onPress works"
```

### 4. Request Types

```
"Create the function with proper TypeScript types. 
Use the Order interface from types/index.ts"
```

### 5. Reference Other Files

```
"Update authStore.ts to also handle the new fields 
from User interface in types/index.ts"
```

---

## Common Mistakes to Avoid

### ❌ Don't: Use vague requests
**Bad**: "Make it better"
**Good**: "Add loading state with spinner while submitting"

### ❌ Don't: Skip testing
**Bad**: Apply Claude's code, commit immediately
**Good**: Apply → Test on simulator → Commit

### ❌ Don't: Accept code blindly
**Bad**: Click accept without reading
**Good**: Read the code, understand it, then accept

### ❌ Don't: Generate everything at once
**Bad**: "Build the entire OrderEntryScreen with all features"
**Good**: Generate piece by piece - product grid first, then summary, then form

---

## Claude Code vs Manual Coding

### Time Comparison

| Task | Manual | With Claude Code |
|------|--------|------------------|
| Create component | 30 mins | 2 mins |
| Fix TypeScript error | 15 mins | 2 mins |
| Add new feature | 1 hour | 5 mins |
| Refactor code | 1-2 hours | 10 mins |
| Write tests | 30 mins | 5 mins |

**Average savings**: 5-10x faster

---

## Setup Verification

Before coding Monday, verify Claude Code works:

### Test 1: Basic Generation
```
1. Right-click any folder in VS Code
2. "Ask Claude"
3. Type: "Generate a simple hello world component"
4. Verify Claude generates code
5. Verify file is created
```

### Test 2: File Context
```
1. Open any TypeScript file
2. Click Claude icon (sidebar)
3. Ask: "What does this file do?"
4. Verify Claude understands the file
```

### Test 3: Error Fix
```
1. Create a TypeScript error intentionally
2. Right-click → Ask Claude → "Fix this error"
3. Verify Claude suggests fix
4. Apply and verify it works
```

If all 3 work → Claude Code is ready for Monday

---

## When Claude Code Fails

### If extension not loading:
```
1. Close VS Code completely
2. Reopen VS Code
3. Click Claude icon
4. Sign in again if needed
```

### If responses are slow:
```
1. Check internet connection
2. Restart VS Code
3. Try smaller request
4. Use browser chat instead for complex work
```

### If code generated is wrong:
```
1. Don't accept - click "Modify"
2. Provide more specific instructions
3. Reference specific files for context
4. Try again with better prompt
```

---

## Bottom Line

**Claude Code = Your AI pair programmer in VS Code**

- 5-10x faster than manual coding
- Available 24/7 in your editor
- No copy-paste between browsers
- Real-time code generation
- Context-aware suggestions

**Use it for 80% of coding tasks**
**Use browser chat for the other 20%** (strategy, architecture, complex discussions)

---

**Monday 9:00 AM: Right-click → Ask Claude → Build BaoPOS! 🚀**
