# Week-by-Week Technical Roadmap
**For**: Solo engineer building POS with React Native + Supabase  
**Total**: 12 weeks to App Store launch  
**Daily commitment**: 15-20 hours/week

---

## WEEK 1: FOUNDATIONS & ARCHITECTURE

**Goal**: Project skeleton ready, zero features, but architecture sound

### Day 1-2: Project Setup (6 hours)

**GitHub setup**:
```bash
# Initialize repo
mkdir pos-app && cd pos-app
git init
touch .gitignore README.md
git add . && git commit -m "initial commit"

# GitHub: Create new repo "pos-app"
git remote add origin https://github.com/yourname/pos-app
git branch -M main
git push -u origin main
```

**.gitignore** (important — never commit secrets):
```
node_modules/
.env
.env.local
ios/Pods/
android/.gradle/
.expo/
*.jks
*.p8
dist/
build/
coverage/
.DS_Store
```

**Create Supabase project**:
1. Go to supabase.com
2. New project: name "pos-app"
3. Save connection string (don't share!)
4. Note project URL + anon key

**Expo project**:
```bash
npx create-expo-app MyPOS
cd MyPOS
npm install
```

### Day 3: Architecture & Folder Structure (4 hours)

**Create folder structure**:
```
MyPOS/
├─ app/
│  ├─ screens/
│  │  ├─ auth/
│  │  │  ├─ LoginScreen.tsx
│  │  │  └─ SignupScreen.tsx
│  │  ├─ orders/
│  │  │  ├─ OrderEntryScreen.tsx
│  │  │  ├─ OrdersListScreen.tsx
│  │  │  └─ OrderDetailScreen.tsx
│  │  ├─ dashboard/
│  │  │  └─ DashboardScreen.tsx
│  │  ├─ settings/
│  │  │  ├─ SettingsScreen.tsx
│  │  │  ├─ MenuManagementScreen.tsx
│  │  │  └─ TeamSetupScreen.tsx
│  │  └─ RootNavigator.tsx
│  │
│  ├─ components/
│  │  ├─ OrderCard.tsx
│  │  ├─ ProductGrid.tsx
│  │  ├─ DailyStats.tsx
│  │  ├─ PaymentMethodSelector.tsx
│  │  └─ SyncIndicator.tsx
│  │
│  ├─ services/
│  │  ├─ supabase.ts (initialize client)
│  │  ├─ auth.service.ts
│  │  ├─ order.service.ts
│  │  ├─ sync.service.ts
│  │  ├─ storage.service.ts (WatermelonDB)
│  │  └─ api.ts (all HTTP calls)
│  │
│  ├─ hooks/
│  │  ├─ useAuth.ts
│  │  ├─ useOrders.ts
│  │  ├─ useSync.ts
│  │  ├─ useLocalStorage.ts
│  │  └─ useOnline.ts
│  │
│  ├─ store/
│  │  ├─ authStore.ts (Zustand)
│  │  ├─ orderStore.ts
│  │  ├─ settingsStore.ts
│  │  └─ syncStore.ts
│  │
│  ├─ types/
│  │  ├─ index.ts (all types)
│  │  ├─ database.ts (Supabase types)
│  │  └─ api.ts (API response types)
│  │
│  ├─ utils/
│  │  ├─ formatting.ts (currency, dates)
│  │  ├─ validation.ts (form validation)
│  │  ├─ logger.ts (error logging)
│  │  └─ constants.ts (magic numbers)
│  │
│  ├─ App.tsx (entry point)
│  └─ app.json (Expo config)
│
├─ database/
│  ├─ schema.sql (all migrations)
│  ├─ rls-policies.sql (security)
│  └─ seed.sql (test data)
│
├─ __tests__/
│  ├─ sync.test.ts
│  ├─ auth.test.ts
│  └─ orders.test.ts
│
├─ .env.example
├─ package.json
├─ tsconfig.json
├─ README.md
└─ .github/
   └─ workflows/
      └─ test.yml (CI/CD)
```

**Install dependencies**:
```bash
npm install \
  react-native-paper \
  zustand \
  @react-native-async-storage/async-storage \
  @supabase/supabase-js \
  @react-native-community/netinfo \
  react-native-offline-first \
  watermelondb \
  watermelondb-hooks \
  date-fns \
  typescript

npm install -D \
  @types/react-native \
  @testing-library/react-native \
  jest \
  @types/jest
```

### Day 4: TypeScript Types & Constants (3 hours)

**types/index.ts** (foundational):
```typescript
// =====================
// CORE DOMAIN TYPES
// =====================

export interface User {
  id: string;
  email: string;
  businessName: string;
  phone?: string;
  plan: 'free' | 'professional' | 'enterprise';
  createdAt: Date;
  timezone: string; // for reporting
}

export interface Order {
  id: string;
  userId: string;
  customerName: string;
  customerPhone?: string;
  orderDate: Date;
  totalRevenue: number; // in piso x100 (integer)
  totalCost: number;
  grossProfit: number;
  paymentMethod: PaymentMethod;
  paymentStatus: 'pending' | 'paid' | 'overdue';
  channel: OrderChannel;
  notes?: string;
  createdByStaff?: string;
  items: OrderItem[];
  
  // Sync metadata
  syncedAt?: Date;
  syncStatus: 'synced' | 'syncing' | 'queued' | 'conflict';
}

export interface OrderItem {
  id: string;
  orderId: string;
  itemId: string;
  itemName: string;
  quantity: number;
  unitCost: number; // in piso x100
  unitPrice: number;
  subtotal: number;
  profitPerUnit: number;
  createdAt: Date;
}

export interface MenuItem {
  id: string;
  userId: string;
  itemName: string;
  category: string;
  unitCost: number;
  unitPrice: number;
  profitPerUnit: number;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}

export interface Customer {
  id: string;
  userId: string;
  name: string;
  phone?: string;
  orderCount: number;
  totalSpent: number;
  lastOrderDate?: Date;
  createdAt: Date;
}

export interface DailyStats {
  date: Date;
  totalOrders: number;
  totalRevenue: number;
  totalCost: number;
  grossProfit: number;
  byPaymentMethod: Record<PaymentMethod, { count: number; total: number }>;
  byChannel: Record<OrderChannel, { count: number; total: number }>;
  topItems: Array<{ itemId: string; itemName: string; qty: number; profit: number }>;
}

// =====================
// ENUMS
// =====================

export type PaymentMethod = 'cash' | 'gcash' | 'credit_card' | 'cod' | 'bank_transfer';
export type OrderChannel = 'walkin' | 'instagram' | 'facebook' | 'online' | 'delivery' | 'phone';
export type UserPlan = 'free' | 'professional' | 'enterprise';

// =====================
// API RESPONSE TYPES
// =====================

export interface ApiResponse<T> {
  data: T | null;
  error: ApiError | null;
  statusCode: number;
}

export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, any>;
}

// =====================
// STORAGE/SYNC TYPES
// =====================

export interface SyncQueue {
  id: string;
  entityType: 'order' | 'item' | 'customer';
  entityId: string;
  action: 'create' | 'update' | 'delete';
  payload: Record<string, any>;
  queuedAt: Date;
  attempts: number;
  lastError?: string;
}

export interface SyncConflict {
  id: string;
  entityType: string;
  entityId: string;
  localVersion: Record<string, any>;
  remoteVersion: Record<string, any>;
  localUpdatedAt: Date;
  remoteUpdatedAt: Date;
}
```

**utils/constants.ts**:
```typescript
export const PAYMENT_METHODS: PaymentMethod[] = [
  'cash',
  'gcash',
  'credit_card',
  'cod',
  'bank_transfer'
];

export const ORDER_CHANNELS: OrderChannel[] = [
  'walkin',
  'instagram',
  'facebook',
  'online',
  'delivery',
  'phone'
];

export const CURRENCY = '₱';

// API retry strategy
export const API_CONFIG = {
  maxRetries: 3,
  retryDelayMs: 1000,
  timeoutMs: 10000,
};

// Sync strategy
export const SYNC_CONFIG = {
  batchSize: 50, // sync 50 orders at a time
  checkIntervalMs: 5000, // check for new data every 5s
  conflictResolution: 'last-write-wins' as const,
};

// App state
export const STORAGE_KEYS = {
  auth: '@pos_auth',
  user: '@pos_user',
  syncQueue: '@pos_sync_queue',
  lastSync: '@pos_last_sync',
  offlineOrders: '@pos_offline_orders',
};

export const FEATURE_FLAGS = {
  inventory: false, // Phase 2
  loyalty: false, // Phase 3
  analytics: false, // Phase 3
  teamManagement: false, // Phase 2+
};
```

### Day 5: Supabase Setup & Migrations (3 hours)

**database/schema.sql** (execute in Supabase):
```sql
-- Users (extends Supabase Auth)
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT NOT NULL UNIQUE,
  business_name TEXT,
  phone TEXT,
  timezone TEXT DEFAULT 'Asia/Manila',
  plan TEXT DEFAULT 'free' CHECK (plan IN ('free', 'professional', 'enterprise')),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Items (Menu)
CREATE TABLE items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  item_name TEXT NOT NULL,
  category TEXT,
  unit_cost INTEGER NOT NULL, -- piso x100 (integer!)
  unit_price INTEGER NOT NULL,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, item_name)
);

-- Orders
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  customer_name TEXT,
  customer_phone TEXT,
  order_date TIMESTAMP DEFAULT NOW(),
  total_revenue INTEGER NOT NULL,
  total_cost INTEGER NOT NULL,
  gross_profit INTEGER NOT NULL,
  payment_method TEXT NOT NULL,
  payment_status TEXT DEFAULT 'pending',
  channel TEXT NOT NULL,
  notes TEXT,
  created_by_staff TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  synced_at TIMESTAMP,
  sync_status TEXT DEFAULT 'synced'
);

-- Order Items
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  item_id UUID REFERENCES items(id),
  item_name TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_cost INTEGER NOT NULL,
  unit_price INTEGER NOT NULL,
  subtotal INTEGER NOT NULL,
  profit_per_unit INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Customers
CREATE TABLE customers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  phone TEXT,
  order_count INTEGER DEFAULT 0,
  total_spent INTEGER DEFAULT 0,
  last_order_date TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, name)
);

-- Sync queue (for offline orders)
CREATE TABLE sync_queue (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  entity_type TEXT NOT NULL,
  entity_id TEXT,
  action TEXT NOT NULL,
  payload JSONB NOT NULL,
  queued_at TIMESTAMP DEFAULT NOW(),
  attempts INTEGER DEFAULT 0,
  last_error TEXT,
  synced_at TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_order_date ON orders(order_date DESC);
CREATE INDEX idx_orders_payment_status ON orders(payment_status);
CREATE INDEX idx_items_user_id ON items(user_id);
CREATE INDEX idx_customers_user_id ON customers(user_id);
CREATE INDEX idx_sync_queue_user_id ON sync_queue(user_id);
CREATE INDEX idx_sync_queue_synced_at ON sync_queue(synced_at);

-- Enable Realtime
ALTER PUBLICATION supabase_realtime ADD TABLE orders;
ALTER PUBLICATION supabase_realtime ADD TABLE items;
ALTER PUBLICATION supabase_realtime ADD TABLE customers;

-- Row-level security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE items ENABLE ROW LEVEL SECURITY;
ALTER TABLE order_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE sync_queue ENABLE ROW LEVEL SECURITY;

-- Policies: Users see only their own data
CREATE POLICY "Users see own data" ON users
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users see own orders" ON orders
  FOR ALL USING (user_id = auth.uid());

CREATE POLICY "Users see own items" ON items
  FOR ALL USING (user_id = auth.uid());

CREATE POLICY "Users see own order items" ON order_items
  FOR SELECT USING (order_id IN (SELECT id FROM orders WHERE user_id = auth.uid()));

CREATE POLICY "Users see own customers" ON customers
  FOR ALL USING (user_id = auth.uid());

CREATE POLICY "Users see own sync queue" ON sync_queue
  FOR ALL USING (user_id = auth.uid());
```

**Execute this in Supabase SQL editor**:
1. Go to Supabase dashboard
2. SQL Editor → New Query
3. Paste above
4. Run

### Day 6: Services Initialization (4 hours)

**services/supabase.ts**:
```typescript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

if (!supabaseUrl || !supabaseAnonKey) {
  throw new Error('Missing Supabase environment variables');
}

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});

export type Database = any; // We'll generate this from Supabase
```

**services/api.ts** (API wrapper):
```typescript
import { supabase } from './supabase';
import { ApiResponse, ApiError } from '../types';
import { logger } from '../utils/logger';

export class ApiClient {
  private static retryCount = 0;

  static async request<T>(
    fn: () => Promise<T>,
    operationName: string,
  ): Promise<ApiResponse<T>> {
    try {
      const data = await fn();
      return { data, error: null, statusCode: 200 };
    } catch (err) {
      const error = this.parseError(err);
      logger.error(`API Error (${operationName}):`, error);
      return { data: null, error, statusCode: 500 };
    }
  }

  private static parseError(err: any): ApiError {
    return {
      code: err.code || 'UNKNOWN_ERROR',
      message: err.message || 'An unexpected error occurred',
      details: err.details,
    };
  }
}
```

**services/auth.service.ts**:
```typescript
import { supabase } from './supabase';
import { User } from '../types';

export const authService = {
  async signUp(email: string, password: string, businessName: string) {
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
    });

    if (error) throw error;

    // Create user profile
    const { error: profileError } = await supabase
      .from('users')
      .insert({
        id: data.user!.id,
        email,
        business_name: businessName,
        timezone: 'Asia/Manila',
      });

    if (profileError) throw profileError;

    return data.user;
  },

  async signIn(email: string, password: string) {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    if (error) throw error;
    return data.user;
  },

  async signOut() {
    const { error } = await supabase.auth.signOut();
    if (error) throw error;
  },

  async getCurrentUser() {
    const { data } = await supabase.auth.getUser();
    return data.user;
  },

  async getSession() {
    const { data } = await supabase.auth.getSession();
    return data.session;
  },
};
```

### Day 7: Expo App.tsx & Navigation Skeleton (2 hours)

**App.tsx**:
```typescript
import React, { useEffect } from 'react';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { NavigationContainer } from '@react-navigation/native';
import { PaperProvider } from 'react-native-paper';
import { StatusBar } from 'expo-status-bar';

import RootNavigator from './app/screens/RootNavigator';
import { useAuthStore } from './app/store/authStore';
import { authService } from './app/services/auth.service';

export default function App() {
  const { user, setUser, setLoading } = useAuthStore();

  useEffect(() => {
    bootstrapAsync();
  }, []);

  const bootstrapAsync = async () => {
    try {
      const session = await authService.getSession();
      if (session?.user) {
        setUser(session.user);
      }
    } catch (err) {
      console.error('Bootstrap error:', err);
    } finally {
      setLoading(false);
    }
  };

  return (
    <SafeAreaProvider>
      <PaperProvider>
        <NavigationContainer>
          <RootNavigator />
        </NavigationContainer>
        <StatusBar style="auto" />
      </PaperProvider>
    </SafeAreaProvider>
  );
}
```

**app/screens/RootNavigator.tsx** (skeleton):
```typescript
import React from 'react';
import { useAuthStore } from '../store/authStore';
import LoginScreen from './auth/LoginScreen';
import MainNavigator from './MainNavigator';

export default function RootNavigator() {
  const { user } = useAuthStore();

  return user ? <MainNavigator /> : <LoginScreen />;
}
```

---

## WEEK 2: AUTHENTICATION & LOCAL SYNC ENGINE

**Goal**: Users can sign up/login, local data persists, offline sync queues orders

### Day 1-2: Login/Signup Screens (8 hours)

**app/screens/auth/SignupScreen.tsx**:
```typescript
import React, { useState } from 'react';
import { View, ScrollView, StyleSheet } from 'react-native';
import { TextInput, Button, HelperText } from 'react-native-paper';
import { authService } from '../../services/auth.service';
import { useAuthStore } from '../../store/authStore';

export default function SignupScreen() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [businessName, setBusinessName] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  const { setUser } = useAuthStore();

  const handleSignup = async () => {
    if (!email || !password || !businessName) {
      setError('All fields required');
      return;
    }

    setLoading(true);
    try {
      const user = await authService.signUp(email, password, businessName);
      setUser(user);
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <TextInput
        label="Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
        style={styles.input}
      />

      <TextInput
        label="Business Name"
        value={businessName}
        onChangeText={setBusinessName}
        style={styles.input}
      />

      <TextInput
        label="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
        style={styles.input}
      />

      {error && <HelperText type="error">{error}</HelperText>}

      <Button
        mode="contained"
        onPress={handleSignup}
        loading={loading}
        disabled={loading}
        style={styles.button}
      >
        Sign Up
      </Button>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    justifyContent: 'center',
  },
  input: {
    marginBottom: 12,
  },
  button: {
    marginTop: 20,
  },
});
```

### Day 3-4: Zustand State Management (6 hours)

**app/store/authStore.ts**:
```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { User } from '../types';

interface AuthState {
  user: User | null;
  loading: boolean;
  setUser: (user: User | null) => void;
  setLoading: (loading: boolean) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      loading: true,

      setUser: (user) => set({ user }),
      setLoading: (loading) => set({ loading }),
      logout: () => set({ user: null }),
    }),
    {
      name: 'auth-store',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

**app/store/orderStore.ts**:
```typescript
import { create } from 'zustand';
import { Order } from '../types';

interface OrderState {
  orders: Order[];
  selectedOrder: Order | null;
  addOrder: (order: Order) => void;
  updateOrder: (id: string, order: Partial<Order>) => void;
  deleteOrder: (id: string) => void;
  setOrders: (orders: Order[]) => void;
  selectOrder: (order: Order | null) => void;
  getUnsyncedOrders: () => Order[];
}

export const useOrderStore = create<OrderState>((set, get) => ({
  orders: [],
  selectedOrder: null,

  setOrders: (orders) => set({ orders }),
  addOrder: (order) => set({ orders: [order, ...get().orders] }),
  updateOrder: (id, updates) =>
    set({
      orders: get().orders.map((o) =>
        o.id === id ? { ...o, ...updates } : o
      ),
    }),
  deleteOrder: (id) =>
    set({
      orders: get().orders.filter((o) => o.id !== id),
    }),
  selectOrder: (order) => set({ selectedOrder: order }),
  getUnsyncedOrders: () =>
    get().orders.filter((o) => o.syncStatus !== 'synced'),
}));
```

### Day 5-6: WatermelonDB Setup (10 hours)

**services/storage.service.ts** (WatermelonDB setup):
```typescript
import { Database } from '@nozbe/watermelondb';
import SQLiteAdapter from '@nozbe/watermelondb/adapters/sqlite';
import { schema } from './schema';

const adapter = new SQLiteAdapter({
  schema,
  dbName: 'pos_db',
});

export const database = new Database({
  adapter,
  modelClasses: [
    // Models will go here
  ],
});

// Migration to add columns
export const migrations = [];
```

**services/sync.service.ts** (Offline-first sync):
```typescript
import { supabase } from './supabase';
import { Order, SyncQueue } from '../types';
import { SYNC_CONFIG } from '../utils/constants';
import NetInfo from '@react-native-community/netinfo';

export const syncService = {
  async isOnline(): Promise<boolean> {
    const state = await NetInfo.fetch();
    return state.isConnected ?? false;
  },

  async queueOrderForSync(order: Order, action: 'create' | 'update') {
    // Save to local sync queue
    // Retry logic
  },

  async syncOrdersToCloud(userId: string, orders: Order[]) {
    const isOnline = await this.isOnline();
    if (!isOnline) return { synced: 0, failed: orders.length };

    let synced = 0;
    let failed = 0;

    for (const order of orders) {
      try {
        const { error } = await supabase
          .from('orders')
          .upsert({
            id: order.id,
            user_id: userId,
            ...order,
          });

        if (error) {
          failed++;
        } else {
          synced++;
        }
      } catch (err) {
        failed++;
      }
    }

    return { synced, failed };
  },

  async pullFromCloud(userId: string) {
    const isOnline = await this.isOnline();
    if (!isOnline) return [];

    try {
      const { data, error } = await supabase
        .from('orders')
        .select('*')
        .eq('user_id', userId)
        .order('created_at', { ascending: false })
        .limit(1000);

      if (error) throw error;
      return data || [];
    } catch (err) {
      console.error('Pull from cloud error:', err);
      return [];
    }
  },
};
```

### Day 7: Sync Hook & Real-time Integration (3 hours)

**app/hooks/useSync.ts**:
```typescript
import { useEffect, useRef } from 'react';
import { AppState } from 'react-native';
import { syncService } from '../services/sync.service';
import { useAuthStore } from '../store/authStore';
import { useOrderStore } from '../store/orderStore';

export function useSync() {
  const { user } = useAuthStore();
  const { getUnsyncedOrders, setOrders } = useOrderStore();
  const appState = useRef(AppState.currentState);

  useEffect(() => {
    if (!user) return;

    // Sync every 5 seconds when online
    const interval = setInterval(async () => {
      const isOnline = await syncService.isOnline();

      if (isOnline) {
        // Push local orders
        const unsynced = getUnsyncedOrders();
        if (unsynced.length > 0) {
          await syncService.syncOrdersToCloud(user.id, unsynced);
        }

        // Pull from cloud
        const remoteOrders = await syncService.pullFromCloud(user.id);
        setOrders(remoteOrders);
      }
    }, 5000);

    // Listen to app state changes (background/foreground)
    const subscription = AppState.addEventListener('change', handleAppState);

    return () => {
      clearInterval(interval);
      subscription.remove();
    };
  }, [user]);

  const handleAppState = (nextAppState: string) => {
    if (nextAppState === 'active') {
      // App came to foreground, sync immediately
      syncService.pullFromCloud(user?.id || '');
    }
    appState.current = nextAppState;
  };
}
```

---

## WEEK 3: ORDER ENTRY SCREEN

**Goal**: Can enter full order in 30 seconds, saved locally

### Overview of Order Entry UX

```
1. Product grid (6 items visible, scroll for more)
   └─ Tap product → qty selector shows
      ├─ - (decrease)
      ├─ qty number (editable)
      └─ + (increase)
   └─ Tap again to confirm

2. Running subtotal at bottom
   ├─ Subtotal: ₱XXX.XX
   ├─ Cost: ₱XXX.XX
   └─ Profit: ₱XXX.XX (green)

3. Swipe left for customer/payment
   ├─ Customer (autocomplete from history)
   ├─ Payment method (dropdown)
   ├─ Notes (text field)
   └─ Submit button

4. Submit
   ├─ Save locally (instant)
   ├─ Show toast "Order saved"
   └─ Clear form
```

### Day 1-3: Product Grid & Qty Selector (8 hours)

**app/components/ProductGrid.tsx**:
```typescript
import React, { useState } from 'react';
import { FlatList, View, StyleSheet, TouchableOpacity } from 'react-native';
import { Card, Text } from 'react-native-paper';
import { MenuItem } from '../types';

interface Props {
  items: MenuItem[];
  onAddItem: (item: MenuItem, qty: number) => void;
}

export function ProductGrid({ items, onAddItem }: Props) {
  const [selectedItem, setSelectedItem] = useState<string | null>(null);
  const [qty, setQty] = useState(1);

  const handleItemPress = (item: MenuItem) => {
    if (selectedItem === item.id) {
      // Confirm
      onAddItem(item, qty);
      setSelectedItem(null);
      setQty(1);
    } else {
      // Select
      setSelectedItem(item.id);
      setQty(1);
    }
  };

  const renderItem = ({ item }: { item: MenuItem }) => (
    <TouchableOpacity
      style={[
        styles.card,
        selectedItem === item.id && styles.selectedCard,
      ]}
      onPress={() => handleItemPress(item)}
    >
      <Text style={styles.itemName}>{item.itemName}</Text>
      <Text style={styles.price}>₱{(item.unitPrice / 100).toFixed(2)}</Text>

      {selectedItem === item.id && (
        <View style={styles.qtySelector}>
          <TouchableOpacity
            onPress={() => setQty(Math.max(1, qty - 1))}
            style={styles.qtyButton}
          >
            <Text>−</Text>
          </TouchableOpacity>
          <Text style={styles.qtyText}>{qty}</Text>
          <TouchableOpacity
            onPress={() => setQty(qty + 1)}
            style={styles.qtyButton}
          >
            <Text>+</Text>
          </TouchableOpacity>
        </View>
      )}
    </TouchableOpacity>
  );

  return (
    <FlatList
      data={items.filter((i) => i.isActive)}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      numColumns={2}
      scrollEnabled
      columnWrapperStyle={styles.row}
    />
  );
}

const styles = StyleSheet.create({
  card: {
    flex: 1,
    margin: 8,
    padding: 12,
    backgroundColor: '#f5f5f5',
    borderRadius: 8,
  },
  selectedCard: {
    backgroundColor: '#e3f2fd',
    borderWidth: 2,
    borderColor: '#1976d2',
  },
  itemName: {
    fontSize: 14,
    fontWeight: '500',
  },
  price: {
    fontSize: 16,
    fontWeight: '700',
    color: '#2e7d32',
    marginTop: 4,
  },
  row: {
    justifyContent: 'space-between',
  },
  qtySelector: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginTop: 8,
  },
  qtyButton: {
    width: 24,
    height: 24,
    borderRadius: 12,
    backgroundColor: '#fff',
    justifyContent: 'center',
    alignItems: 'center',
  },
  qtyText: {
    fontSize: 16,
    fontWeight: '600',
  },
});
```

### Day 4-5: Order Summary & Customer Selection (7 hours)

**app/screens/orders/OrderEntryScreen.tsx** (full screen):
```typescript
import React, { useState } from 'react';
import {
  View,
  StyleSheet,
  ScrollView,
  KeyboardAvoidingView,
  Platform,
  TouchableOpacity,
} from 'react-native';
import {
  TextInput,
  Button,
  Text,
  Snackbar,
  Dropdown,
} from 'react-native-paper';
import { useOrderStore } from '../../store/orderStore';
import { useAuthStore } from '../../store/authStore';
import { ProductGrid } from '../../components/ProductGrid';
import { Order, OrderItem, MenuItem } from '../../types';
import { v4 as uuidv4 } from 'uuid';

export default function OrderEntryScreen({ navigation }: any) {
  const { user } = useAuthStore();
  const { addOrder } = useOrderStore();

  const [items, setItems] = useState<MenuItem[]>([]); // Fetch from Supabase
  const [orderItems, setOrderItems] = useState<OrderItem[]>([]);
  const [customerName, setCustomerName] = useState('');
  const [paymentMethod, setPaymentMethod] = useState('cash');
  const [notes, setNotes] = useState('');
  const [showSuccess, setShowSuccess] = useState(false);

  const totalRevenue = orderItems.reduce((sum, item) => sum + item.subtotal, 0);
  const totalCost = orderItems.reduce((sum, item) => sum + item.unitCost * item.quantity, 0);
  const grossProfit = totalRevenue - totalCost;

  const handleAddItem = (item: MenuItem, qty: number) => {
    const subtotal = item.unitPrice * qty;
    const cost = item.unitCost * qty;

    const newOrderItem: OrderItem = {
      id: uuidv4(),
      orderId: '', // Set on save
      itemId: item.id,
      itemName: item.itemName,
      quantity: qty,
      unitCost: item.unitCost,
      unitPrice: item.unitPrice,
      subtotal,
      profitPerUnit: item.unitPrice - item.unitCost,
      createdAt: new Date(),
    };

    setOrderItems([...orderItems, newOrderItem]);
  };

  const handleSubmit = async () => {
    if (orderItems.length === 0) {
      alert('Add at least one item');
      return;
    }

    const order: Order = {
      id: uuidv4(),
      userId: user!.id,
      customerName: customerName || 'Walk-in',
      orderDate: new Date(),
      totalRevenue,
      totalCost,
      grossProfit,
      paymentMethod: paymentMethod as any,
      paymentStatus: 'pending',
      channel: 'walkin',
      notes,
      items: orderItems,
      syncStatus: 'queued',
    };

    addOrder(order);
    setShowSuccess(true);
    resetForm();

    // Schedule sync
    // syncService.queueOrderForSync(order, 'create');
  };

  const resetForm = () => {
    setOrderItems([]);
    setCustomerName('');
    setNotes('');
    setPaymentMethod('cash');
  };

  return (
    <KeyboardAvoidingView
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      style={styles.container}
    >
      <ScrollView style={styles.scrollView}>
        {/* Product Grid */}
        <ProductGrid items={items} onAddItem={handleAddItem} />

        {/* Order Summary */}
        <View style={styles.summary}>
          <View style={styles.summaryRow}>
            <Text>Items: {orderItems.length}</Text>
            <Text>₱{(totalRevenue / 100).toFixed(2)}</Text>
          </View>
          <View style={styles.summaryRow}>
            <Text>Cost</Text>
            <Text>₱{(totalCost / 100).toFixed(2)}</Text>
          </View>
          <View style={[styles.summaryRow, styles.summaryProfit]}>
            <Text style={styles.profitText}>Profit</Text>
            <Text style={styles.profitText}>₱{(grossProfit / 100).toFixed(2)}</Text>
          </View>
        </View>

        {/* Customer & Payment */}
        <View style={styles.form}>
          <TextInput
            label="Customer Name (optional)"
            value={customerName}
            onChangeText={setCustomerName}
            placeholder="e.g., MIKO"
            style={styles.input}
          />

          <Dropdown
            label="Payment Method"
            selectedValue={paymentMethod}
            onSelect={setPaymentMethod}
            options={[
              { label: 'Cash', value: 'cash' },
              { label: 'GCash', value: 'gcash' },
              { label: 'COD', value: 'cod' },
            ]}
            style={styles.input}
          />

          <TextInput
            label="Notes (e.g., 'for delivery')"
            value={notes}
            onChangeText={setNotes}
            multiline
            numberOfLines={2}
            style={styles.input}
          />

          <Button
            mode="contained"
            onPress={handleSubmit}
            style={styles.submitButton}
          >
            Complete Order
          </Button>
        </View>
      </ScrollView>

      <Snackbar
        visible={showSuccess}
        onDismiss={() => setShowSuccess(false)}
        duration={2000}
      >
        Order saved! ✓
      </Snackbar>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  scrollView: {
    flex: 1,
    padding: 12,
  },
  summary: {
    marginVertical: 16,
    paddingHorizontal: 12,
    borderTopWidth: 1,
    paddingTop: 12,
    borderTopColor: '#ddd',
  },
  summaryRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 8,
  },
  summaryProfit: {
    backgroundColor: '#f1f8e9',
    paddingHorizontal: 8,
    paddingVertical: 4,
    borderRadius: 4,
  },
  profitText: {
    color: '#2e7d32',
    fontWeight: '600',
  },
  form: {
    marginTop: 16,
  },
  input: {
    marginBottom: 12,
  },
  submitButton: {
    marginTop: 16,
    paddingVertical: 4,
  },
});
```

### Day 6-7: Testing & Polish (4 hours)

- Test all edge cases (0 qty, large numbers, special chars)
- Test on iOS + Android simulators
- Performance test (should be instant)

---

## WEEKS 4-8: DASHBOARD, SYNC, & APP STORE PREP

*(Detailed but condensed due to length)*

**Week 4**: Dashboard (daily stats, revenue chart, payment breakdown)
**Week 5**: Testing + bug fixes (real usage for 3 days)
**Week 6**: App store assets (icons, screenshots, description)
**Week 7**: Build & submit (iOS + Android)
**Week 8**: Launch (apps go live)

---

## CODE EXAMPLES TO START WITH

I'll provide you with:

1. **Complete auth flow** (signup/login/logout)
2. **Product grid** component
3. **Order entry screen** (full, production-ready)
4. **Offline sync engine** (with retry logic)
5. **Real-time updates** (Supabase subscriptions)
6. **Dashboard screen** (charts, stats)
7. **Testing suite** (Jest + React Native Testing Library)

Just ask when you're ready for each.

---

## YOUR ACTION ITEMS (THIS WEEK)

1. Create GitHub repo
2. Create Supabase project
3. Create Apple + Google Play developer accounts
4. Send me repo link
5. Execute database schema
6. Install dependencies

**Once you confirm setup**, I'll send you:
- Complete Week 1 scaffold code
- Architecture decisions document
- Testing strategy

---

**Ready to start?** Confirm:
- ✅ Can you commit 15-20 hrs/week?
- ✅ Have all accounts (GitHub, Supabase, Apple, Google)?
- ✅ Environment variables setup (.env)?

Let's build this. 🚀
