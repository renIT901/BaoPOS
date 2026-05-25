# Solo Engineer POS Build - Quick Reference

---

## SETUP CHECKLIST (THIS WEEK)

```bash
# 1. Create GitHub repo
git init pos-app
cd pos-app
git remote add origin <your-repo>

# 2. Create Supabase project
# → supabase.com → New project → name: "pos-app"
# → Copy project URL + anon key

# 3. Create .env file (NEVER COMMIT THIS)
cat > .env << EOF
EXPO_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=xxx
EOF

# 4. Initialize Expo
npx create-expo-app MyPOS
cd MyPOS
npm install react-native-paper zustand @supabase/supabase-js

# 5. Execute database schema
# → Supabase SQL editor → paste database/schema.sql
```

---

## KEY ARCHITECTURE DECISIONS

**Why Supabase?**
- ✅ PostgreSQL (not proprietary Firestore)
- ✅ Cheap at scale (pay per active user, not per read)
- ✅ Full control of your data
- ✅ Easy to white-label later

**Why React Native (not Flutter)?**
- ✅ You know JavaScript/TypeScript
- ✅ Single codebase for iOS + Android
- ✅ Faster to market
- ✅ Large ecosystem

**Why WatermelonDB (not Redux)?**
- ✅ Built for offline-first (not bolted on)
- ✅ SQLite syncing with server
- ✅ Query-like syntax (easy to learn)
- ✅ <50KB (vs Redux 100KB+)

**Why Zustand (not Context API)?**
- ✅ Simple (no boilerplate)
- ✅ Fast (no re-render spam)
- ✅ Handles persistence (localStorage)
- ✅ Good for small teams

---

## PRICING IN PHP (PISO)

**Multiply by 100, store as INTEGER** (never float!)

```typescript
// Storing ₱1,299.99
const priceInPiso = 1299.99;
const priceInDB = Math.round(priceInPiso * 100); // 129999

// Displaying
const display = (priceInDB / 100).toFixed(2); // "1299.99"

// Formatting
const formatted = new Intl.NumberFormat('tl-PH', {
  style: 'currency',
  currency: 'PHP',
}).format(priceInDB / 100); // "₱1,299.99"
```

---

## CRITICAL PATTERNS

### 1. Offline-First Order Entry

```typescript
// user enters order
const order = {
  id: uuidv4(),
  items: [...],
  totalRevenue,
  syncStatus: 'queued', // ← mark for sync
};

// save to local DB immediately
await localDB.orders.create(order);

// show in UI instantly
orderStore.addOrder(order);

// try to sync in background
syncService.queueOrderForSync(order, 'create');
```

### 2. Real-time Sync with Conflict Resolution

```typescript
const syncEngine = {
  async sync() {
    const online = await this.isOnline();
    if (!online) return;

    // Push local changes
    const queued = orderStore.getUnsyncedOrders();
    for (const order of queued) {
      const { data, error } = await supabase
        .from('orders')
        .upsert(order)
        .select();

      if (!error) {
        // Mark as synced
        order.syncStatus = 'synced';
        order.syncedAt = new Date();
      }
    }

    // Pull remote changes
    const remote = await supabase
      .from('orders')
      .select('*')
      .gt('updated_at', lastSync);

    // Merge: remote wins if conflict
    for (const r of remote) {
      const local = orderStore.orders.find(o => o.id === r.id);
      if (local && local.updated_at > r.updated_at) {
        // Keep local
      } else {
        // Update to remote
        orderStore.updateOrder(r.id, r);
      }
    }

    lastSync = new Date();
  }
};
```

### 3. Component Structure (Order Entry)

```
OrderEntryScreen.tsx (container)
├─ state: [orderItems, customerName, paymentMethod, ...]
├─ handlers: addItem, removeItem, submit
└─ render
   ├─ ProductGrid (component)
   ├─ OrderSummary (component)
   ├─ CustomerPaymentForm (component)
   └─ SubmitButton
```

---

## PERFORMANCE TIPS

**What's fast enough?**
- Order entry: <100ms (local only)
- Sync 100 orders: <500ms
- Dashboard load: <1s
- Search customers: <200ms

**How to measure?**
```typescript
// in hooks
const start = performance.now();
// ... operation
const duration = performance.now() - start;
logger.info(`Operation took ${duration}ms`);
```

**Common bottlenecks & fixes**:
| Issue | Fix |
|-------|-----|
| Long list scroll lag | FlatList `maxToRenderPerBatch=10` |
| Slow sync | Batch 50 orders per request |
| DB query slow | Add indexes (already in schema) |
| Bundle size | Use Expo for code splitting |

---

## TESTING STRATEGY

**What to test**:
```typescript
// ✅ CRITICAL (unit tests)
- Sync logic (offline/online)
- Profit calculation
- Currency formatting
- Auth (signup/login/logout)

// ⚠️ IMPORTANT (integration tests)
- Order entry → save → sync
- Dashboard loads real data
- Conflict resolution

// ℹ️ NICE-TO-HAVE (e2e tests)
- Full user journey
- App store submission
```

**Run tests before submission**:
```bash
npm test -- --coverage

# Target: >80% coverage on critical paths
```

---

## APP STORE SUBMISSION CHECKLIST

**Before submit**:
- [ ] Version 1.0.0 in app.json + package.json
- [ ] Privacy policy (link in app store)
- [ ] App icon (1024x1024, no transparency)
- [ ] Screenshots (6 per platform, 5 key screens)
- [ ] App description (150 words max)
- [ ] Keywords (5-10 relevant words)
- [ ] Contact email (for support)
- [ ] Test on real device (not just simulator!)
- [ ] No console.log statements
- [ ] No hardcoded API keys (use .env)

**iOS specific**:
- [ ] Xcode build (from Expo)
- [ ] App identifier (reverse domain: com.yourname.pos)
- [ ] Certificates (from Apple Developer)
- [ ] Privacy manifest (required for iOS 17+)

**Android specific**:
- [ ] Play Store keystore
- [ ] Signed APK/AAB
- [ ] Content rating (PEGI 3, no violence)

---

## DEBUGGING COMMON ISSUES

**"Order not syncing"**
```typescript
// Check:
1. Is network online? logger.info(await NetInfo.fetch())
2. Is Supabase reachable? Test from browser
3. Is RLS policy correct? Check row_level_security
4. Check error: console.log(error.message)

// Fix:
const { data, error } = await supabase.from('orders').select();
if (error) console.error('RLS error:', error);
```

**"State not updating UI"**
```typescript
// Check:
1. Using useOrderStore hooks?
2. Is state change triggering re-render?
3. Are you mutating directly? DON'T.

// Fix:
// ❌ Wrong
orders[0].name = 'new';

// ✅ Right
setOrders(orders.map((o, i) => 
  i === 0 ? {...o, name: 'new'} : o
));
```

**"Slow database query"**
```sql
-- Check slow queries
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 'xxx' ORDER BY created_at DESC LIMIT 100;

-- Ensure indexes exist
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
```

---

## ENVIRONMENT VARIABLES

**.env** (never commit):
```
EXPO_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=xxxxx.public.key.xxxxx
```

**.env.example** (commit this):
```
EXPO_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=xxx
```

**Load in app**:
```typescript
import { getEnv } from '@react-native-async-storage/async-storage';

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY;

if (!supabaseUrl || !supabaseAnonKey) {
  throw new Error('Missing Supabase env vars');
}
```

---

## COMMUNICATION LOOP WITH ME

**Every day, start with**:
```
[Daily Standup]
- Yesterday: Built order entry screen, 4 hours
- Today: Working on sync engine
- Blockers: None
- Code: [paste 20-line snippet if stuck]
```

**I'll respond with**:
- ✅ Code review
- 🐛 Bug catch
- 🚀 Optimization
- 📚 Best practice link

---

## TIMELINE REALITY CHECK

| Task | Est Hours | Your Time | With Help |
|------|-----------|-----------|-----------|
| Setup | 2 | 1 week | 1 day |
| Auth | 4 | 1 week | 2 days |
| Order entry | 8 | 2 weeks | 4 days |
| Dashboard | 6 | 1.5 weeks | 3 days |
| Sync engine | 10 | 2.5 weeks | 1 week |
| Polish + test | 8 | 1.5 weeks | 1 week |
| App store | 4 | 1 week | 2 days |
| **TOTAL** | **42 hrs** | **12 weeks** | **4-5 weeks** |

**With daily standups + code review, you'll move 3x faster.**

---

## MONTH-BY-MONTH PLAN

**Month 1 (Weeks 1-4)**:
- Week 1: Setup + auth
- Week 2: Order entry working
- Week 3: Dashboard + sync
- Week 4: Testing, bugs

**Month 2 (Weeks 5-8)**:
- Week 5: Final polish
- Week 6: App store assets
- Week 7: Build + submit
- Week 8: Launch! 🎉

**Month 3 (Weeks 9-12)**:
- Week 9: Inventory (Phase 2)
- Week 10: Customer profiles
- Week 11: Analytics
- Week 12: Beta program

---

## WHAT SUCCESS LOOKS LIKE

**By Week 4**:
```
✅ Can enter order in 30 seconds
✅ Profit calculated instantly
✅ No crashes on real usage
✅ Offline mode works
✅ Data syncs when online
```

**By Week 8**:
```
✅ App live on iOS App Store
✅ App live on Google Play
✅ Used in your own business
✅ Zero data loss
✅ Sub-second load times
```

**By Week 12**:
```
✅ Inventory tracking working
✅ Customer repeat-buy buttons
✅ Revenue dashboard
✅ Ready to beta test with 5 SMEs
✅ All bugs from real usage fixed
```

---

## RESOURCES

**Documentation**:
- [Supabase](https://supabase.com/docs)
- [React Native](https://reactnative.dev/docs)
- [Expo](https://docs.expo.dev)
- [TypeScript](https://www.typescriptlang.org/docs)

**Libraries**:
- [React Native Paper](https://callstack.github.io/react-native-paper/)
- [Zustand](https://github.com/pmndrs/zustand)
- [WatermelonDB](https://watermelondb.com/)

**Testing**:
- [Jest](https://jestjs.io/)
- [React Native Testing Library](https://callstack.github.io/react-native-testing-library/)

---

## LET'S GO

**Confirm you're ready**:
- [ ] GitHub repo created + shared
- [ ] Supabase project created + linked
- [ ] Apple + Google accounts ready
- [ ] Can commit 15-20 hrs/week

**Once confirmed**, I'll:
1. Create complete scaffold code
2. Start daily standups
3. Review every piece before you ship
4. Help with architecture decisions
5. Debug blockers in <30 mins

**This is doable. Let's build a business.** 🚀

---

**Next step**: Send me your GitHub repo link + confirm you're ready to start Monday.
