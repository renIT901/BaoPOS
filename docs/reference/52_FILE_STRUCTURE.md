# 52_FILE_STRUCTURE.md

## Your Project Folder Structure

### After Setup (Week 1 Start)

```
BaoPOS/
├── .git/              (Git version control - auto created)
├── .gitignore         (Files to ignore in git)
├── .env              (Your secrets - NOT in git)
├── node_modules/     (Downloaded packages - NOT in git)
├── docs/             (Documentation)
│   ├── foundation/
│   ├── setup/
│   ├── getting-started/
│   ├── building/
│   ├── design/
│   ├── reference/
│   └── archive/
├── app/              (Your app code)
│   ├── types/
│   │   └── index.ts
│   ├── services/
│   │   ├── supabase.ts
│   │   └── auth.service.ts
│   ├── store/
│   │   └── authStore.ts
│   ├── screens/
│   │   ├── auth/
│   │   ├── orders/
│   │   └── dashboard/
│   ├── components/
│   ├── navigation/
│   └── utils/
├── package.json      (Dependencies list)
├── App.tsx          (Main app file)
├── app.json         (Expo config)
└── README.md        (Project info)
```

### Week 1-2 Additions

```
New files you'll create:
app/
├── types/
│   └── index.ts                    (All interfaces)
├── services/
│   ├── supabase.ts                 (DB connection)
│   └── auth.service.ts             (Auth functions)
├── store/
│   └── authStore.ts                (State management)
├── screens/
│   ├── auth/
│   │   ├── LoginScreen.tsx
│   │   └── SignupScreen.tsx
│   ├── orders/
│   │   ├── OrderEntryScreen.tsx
│   │   └── OrdersListScreen.tsx
│   └── dashboard/
│       └── DashboardScreen.tsx
├── components/
│   ├── ProductGrid.tsx
│   ├── OrderSummary.tsx
│   └── Button.tsx
└── navigation/
    ├── RootNavigator.tsx
    ├── AuthNavigator.tsx
    └── MainNavigator.tsx
```

### Week 3-4 Additions

```
app/
├── utils/
│   ├── theme.ts                    (Design tokens)
│   ├── formatting.ts               (Helper functions)
│   └── constants.ts
├── hooks/
│   ├── useAuth.ts
│   ├── useOrders.ts
│   └── useSync.ts
└── components/
    ├── Button.tsx
    ├── Input.tsx
    ├── Card.tsx
    ├── OrderItem.tsx
    └── Stats.tsx
```

### What NOT to Create

```
❌ Don't create: Android/ or iOS/ folders (auto-generated)
❌ Don't create: dist/ or build/ (Expo handles)
❌ Don't create: .env.local (use .env)
❌ Don't manually edit: package-lock.json
❌ Don't touch: node_modules/ (npm manages)
```

---

## Folder Organization Tips

### By Feature
```
Order-related:
├── screens/orders/
├── services/order.service.ts
├── store/orderStore.ts
└── components/OrderItem.tsx

Auth-related:
├── screens/auth/
├── services/auth.service.ts
├── store/authStore.ts
└── components/LoginForm.tsx
```

### By Type (Alternative)
```
screens/          (whole page components)
components/       (reusable pieces)
services/         (API calls, business logic)
store/            (state management)
utils/            (helpers)
types/            (TypeScript interfaces)
```

### We Use: By Feature (first way)
**Easier to find related code**

---

## File Naming Convention

### Components
```
ProductGrid.tsx        (PascalCase, .tsx for JSX)
OrderSummary.tsx
Button.tsx
```

### Services
```
auth.service.ts        (lowercase, .service.ts)
order.service.ts
sync.service.ts
```

### Types
```
index.ts               (export all types from here)
```

### Screens
```
OrderEntryScreen.tsx   (Screen suffix)
DashboardScreen.tsx
LoginScreen.tsx
```

### Stores
```
authStore.ts           (Store suffix, lowercase)
orderStore.ts
```

---

## Git Ignore (Already Set Up)

Files automatically NOT committed to GitHub:
```
node_modules/          (too large)
.env                   (secrets)
dist/
build/
.DS_Store             (Mac files)
*.log
```

**Never commit**: passwords, API keys, secrets

---

## When You Create a New File

1. **Choose the right folder** (app/components, app/screens, etc.)
2. **Use correct naming** (PascalCase for components)
3. **Import/export properly** (TypeScript types)
4. **Test immediately** (npm start, see if it works)
5. **Commit daily** (git commit at 5:00 PM)

---

**Your structure grows naturally as you add features.**
