# React Native Navigation Setup

Complete navigation structure for your POS app. Copy these files into your project.

---

## 1. Navigation Types

**File**: `app/types/navigation.ts`

```typescript
import { NavigatorScreenParams } from '@react-navigation/native';

export type RootStackParamList = {
  LoginStack: NavigatorScreenParams<AuthStackParamList>;
  MainStack: NavigatorScreenParams<MainStackParamList>;
};

export type AuthStackParamList = {
  LoginScreen: undefined;
  SignupScreen: undefined;
};

export type MainStackParamList = {
  OrderEntry: undefined;
  OrderDetail: { orderId: string };
  Dashboard: undefined;
  OrdersList: undefined;
  Settings: undefined;
  MenuManagement: undefined;
};

declare global {
  namespace ReactNavigation {
    interface RootParamList extends RootStackParamList {}
  }
}
```

---

## 2. Root Navigator

**File**: `app/navigation/RootNavigator.tsx`

```typescript
import React, { useEffect } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

import { useAuthStore } from '../store/authStore';
import { authService } from '../services/auth.service';
import AuthNavigator from './AuthNavigator';
import MainNavigator from './MainNavigator';

const Stack = createNativeStackNavigator();

export default function RootNavigator() {
  const { user, setUser, loading, setLoading } = useAuthStore();

  useEffect(() => {
    bootstrapAsync();
  }, []);

  const bootstrapAsync = async () => {
    try {
      const session = await authService.getSession();
      if (session?.user) {
        setUser(session.user as any);
      }
    } catch (err) {
      console.error('Bootstrap error:', err);
    } finally {
      setLoading(false);
    }
  };

  if (loading) {
    return null; // Show splash screen here
  }

  return (
    <NavigationContainer>
      <Stack.Navigator
        screenOptions={{
          headerShown: false,
          animationEnabled: true,
        }}
      >
        {user ? (
          <Stack.Screen
            name="MainStack"
            component={MainNavigator}
            options={{ animationEnabled: false }}
          />
        ) : (
          <Stack.Screen
            name="LoginStack"
            component={AuthNavigator}
            options={{ animationEnabled: false }}
          />
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

---

## 3. Auth Navigator

**File**: `app/navigation/AuthNavigator.tsx`

```typescript
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import type { AuthStackParamList } from '../types/navigation';

import LoginScreen from '../screens/auth/LoginScreen';
import SignupScreen from '../screens/auth/SignupScreen';

const Stack = createNativeStackNavigator<AuthStackParamList>();

export default function AuthNavigator() {
  return (
    <Stack.Navigator
      screenOptions={{
        headerShown: false,
        cardStyle: { backgroundColor: '#fff' },
      }}
    >
      <Stack.Screen
        name="LoginScreen"
        component={LoginScreen}
        options={{ animationEnabled: false }}
      />
      <Stack.Screen
        name="SignupScreen"
        component={SignupScreen}
        options={{
          animationEnabled: true,
          gestureEnabled: true,
        }}
      />
    </Stack.Navigator>
  );
}
```

---

## 4. Main Navigator (Tabs + Modals)

**File**: `app/navigation/MainNavigator.tsx`

```typescript
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import type { MainStackParamList } from '../types/navigation';

import OrderEntryScreen from '../screens/orders/OrderEntryScreen';
import OrderDetailScreen from '../screens/orders/OrderDetailScreen';
import DashboardScreen from '../screens/dashboard/DashboardScreen';
import OrdersListScreen from '../screens/orders/OrdersListScreen';
import SettingsScreen from '../screens/settings/SettingsScreen';

const Stack = createNativeStackNavigator<MainStackParamList>();
const Tab = createBottomTabNavigator();

// Tab Navigator
function OrdersNavigator() {
  return (
    <Stack.Navigator
      screenOptions={{
        headerShown: false,
      }}
    >
      <Stack.Screen
        name="OrderEntry"
        component={OrderEntryScreen}
        options={{ animationEnabled: true }}
      />
      <Stack.Screen
        name="OrderDetail"
        component={OrderDetailScreen}
        options={{
          presentation: 'modal',
          animationEnabled: true,
        }}
      />
    </Stack.Navigator>
  );
}

function DashboardNavigator() {
  return (
    <Stack.Navigator
      screenOptions={{
        headerShown: false,
      }}
    >
      <Stack.Screen
        name="Dashboard"
        component={DashboardScreen}
      />
    </Stack.Navigator>
  );
}

function OrdersListNavigator() {
  return (
    <Stack.Navigator
      screenOptions={{
        headerShown: false,
      }}
    >
      <Stack.Screen
        name="OrdersList"
        component={OrdersListScreen}
      />
    </Stack.Navigator>
  );
}

function SettingsNavigator() {
  return (
    <Stack.Navigator
      screenOptions={{
        headerShown: false,
      }}
    >
      <Stack.Screen
        name="Settings"
        component={SettingsScreen}
      />
      <Stack.Screen
        name="MenuManagement"
        component={MenuManagementScreen}
        options={{
          presentation: 'modal',
        }}
      />
    </Stack.Navigator>
  );
}

// Main Tab Navigator
export default function MainNavigator() {
  return (
    <Tab.Navigator
      screenOptions={{
        headerShown: false,
        tabBarActiveTintColor: '#1976d2',
        tabBarInactiveTintColor: '#999',
        tabBarLabelStyle: {
          fontSize: 11,
          marginTop: -4,
        },
        tabBarStyle: {
          paddingBottom: 4,
          paddingTop: 4,
          height: 56,
          borderTopWidth: 0.5,
          borderTopColor: '#ddd',
          backgroundColor: '#fff',
        },
      }}
    >
      <Tab.Screen
        name="OrderEntry"
        component={OrdersNavigator}
        options={{
          title: 'Order',
          tabBarIcon: ({ color, size }) => (
            <Icon name="plus-circle" color={color} size={size} />
          ),
        }}
      />

      <Tab.Screen
        name="Dashboard"
        component={DashboardNavigator}
        options={{
          title: 'Today',
          tabBarIcon: ({ color, size }) => (
            <Icon name="chart-pie" color={color} size={size} />
          ),
        }}
      />

      <Tab.Screen
        name="OrdersList"
        component={OrdersListNavigator}
        options={{
          title: 'Orders',
          tabBarIcon: ({ color, size }) => (
            <Icon name="list" color={color} size={size} />
          ),
        }}
      />

      <Tab.Screen
        name="Settings"
        component={SettingsNavigator}
        options={{
          title: 'Settings',
          tabBarIcon: ({ color, size }) => (
            <Icon name="settings" color={color} size={size} />
          ),
        }}
      />
    </Tab.Navigator>
  );
}

// Simple icon component (replace with actual icon library)
function Icon({
  name,
  color,
  size,
}: {
  name: string;
  color: string;
  size: number;
}) {
  const iconMap: Record<string, string> = {
    'plus-circle': '➕',
    'chart-pie': '📊',
    list: '📋',
    settings: '⚙️',
  };
  return <Text style={{ fontSize: size, color }}>{iconMap[name]}</Text>;
}
```

---

## 5. App.tsx (Entry Point)

**File**: `App.tsx`

```typescript
import React, { useEffect } from 'react';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { PaperProvider } from 'react-native-paper';
import { StatusBar } from 'expo-status-bar';

import RootNavigator from './app/navigation/RootNavigator';
import { MD3LightTheme } from 'react-native-paper';

const theme = {
  ...MD3LightTheme,
  colors: {
    ...MD3LightTheme.colors,
    primary: '#1976d2',
    secondary: '#f50057',
    success: '#2e7d32',
    warning: '#f57f17',
    error: '#d32f2f',
  },
};

export default function App() {
  return (
    <SafeAreaProvider>
      <PaperProvider theme={theme}>
        <RootNavigator />
        <StatusBar style="auto" />
      </PaperProvider>
    </SafeAreaProvider>
  );
}
```

---

## 6. app.json (Expo Config)

**File**: `app.json`

```json
{
  "expo": {
    "name": "MyPOS",
    "slug": "mypos",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTabletMode": true,
      "bundleIdentifier": "com.yourname.mypos"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.yourname.mypos"
    },
    "web": {
      "favicon": "./assets/favicon.png"
    },
    "plugins": [
      [
        "expo-build-properties",
        {
          "ios": {
            "useFrameworks": "static"
          }
        }
      ]
    ]
  }
}
```

---

## 7. tsconfig.json

**File**: `tsconfig.json`

```json
{
  "extends": "expo/tsconfig",
  "compilerOptions": {
    "strict": true,
    "jsx": "react-native",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "allowSyntheticDefaultImports": true,
    "paths": {
      "@/*": ["*"]
    }
  },
  "include": ["**/*.ts", "**/*.tsx"]
}
```

---

## 8. package.json

**File**: `package.json`

```json
{
  "name": "mypos",
  "version": "1.0.0",
  "main": "node_modules/expo/AppEntry.js",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint .",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "expo": "~50.0.0",
    "react": "18.2.0",
    "react-native": "0.73.0",
    "react-native-paper": "^5.12.0",
    "react-native-screens": "^3.27.0",
    "react-native-safe-area-context": "4.8.2",
    "@react-navigation/native": "^6.1.9",
    "@react-navigation/bottom-tabs": "^6.5.11",
    "@react-navigation/native-stack": "^6.9.17",
    "@supabase/supabase-js": "^2.38.0",
    "@react-native-async-storage/async-storage": "^1.23.0",
    "zustand": "^4.4.1",
    "uuid": "^9.0.1",
    "date-fns": "^2.30.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.37",
    "@types/react-native": "^0.72.16",
    "typescript": "^5.3.3",
    "@testing-library/react-native": "^12.4.0",
    "jest": "^29.7.0",
    "jest-environment-node": "^29.7.0",
    "@types/jest": "^29.5.8"
  },
  "private": true
}
```

---

## Installation Steps

```bash
# 1. Initialize Expo project
npx create-expo-app MyPOS
cd MyPOS

# 2. Install dependencies
npm install \
  react-native-paper \
  react-native-screens \
  react-native-safe-area-context \
  @react-navigation/native \
  @react-navigation/bottom-tabs \
  @react-navigation/native-stack \
  @supabase/supabase-js \
  @react-native-async-storage/async-storage \
  zustand \
  uuid \
  date-fns \
  typescript

# 3. Create folder structure
mkdir -p app/{components,screens/{auth,orders,dashboard,settings},services,store,hooks,types,navigation}

# 4. Copy all files from above into your project

# 5. Start development
npm start
# then press 'i' for iOS or 'a' for Android
```

---

## File Structure

```
MyPOS/
├─ app/
│  ├─ components/
│  │  ├─ ProductGrid.tsx
│  │  └─ OrderSummary.tsx
│  │
│  ├─ screens/
│  │  ├─ auth/
│  │  │  ├─ LoginScreen.tsx
│  │  │  └─ SignupScreen.tsx
│  │  ├─ orders/
│  │  │  ├─ OrderEntryScreen.tsx
│  │  │  ├─ OrderDetailScreen.tsx
│  │  │  └─ OrdersListScreen.tsx
│  │  ├─ dashboard/
│  │  │  └─ DashboardScreen.tsx
│  │  └─ settings/
│  │     ├─ SettingsScreen.tsx
│  │     └─ MenuManagementScreen.tsx
│  │
│  ├─ services/
│  │  ├─ supabase.ts
│  │  ├─ auth.service.ts
│  │  ├─ order.service.ts
│  │  ├─ sync.service.ts
│  │  └─ api.ts
│  │
│  ├─ store/
│  │  ├─ authStore.ts
│  │  ├─ orderStore.ts
│  │  └─ settingsStore.ts
│  │
│  ├─ hooks/
│  │  ├─ useAuth.ts
│  │  ├─ useOrders.ts
│  │  ├─ useSync.ts
│  │  └─ useOnline.ts
│  │
│  ├─ types/
│  │  ├─ index.ts
│  │  ├─ navigation.ts
│  │  └─ database.ts
│  │
│  ├─ navigation/
│  │  ├─ RootNavigator.tsx
│  │  ├─ AuthNavigator.tsx
│  │  └─ MainNavigator.tsx
│  │
│  └─ utils/
│     ├─ formatting.ts
│     ├─ validation.ts
│     ├─ logger.ts
│     └─ constants.ts
│
├─ assets/
│  ├─ icon.png
│  ├─ splash.png
│  └─ adaptive-icon.png
│
├─ __tests__/
│  ├─ auth.test.ts
│  ├─ sync.test.ts
│  └─ orders.test.ts
│
├─ App.tsx
├─ app.json
├─ package.json
├─ tsconfig.json
├─ .env (never commit)
├─ .env.example
└─ .gitignore
```

---

## Next Steps

1. Copy all component files
2. Set up navigation structure
3. Connect to Supabase (database + auth)
4. Test in iOS simulator
5. Test in Android emulator
6. Deploy to TestFlight

You're ready to build! 🚀
